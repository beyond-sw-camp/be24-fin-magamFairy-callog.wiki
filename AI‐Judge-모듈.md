# [Wiki] 광고 산출물 AI 검수 및 분석 (AI Judge Domain)

본 문서는 Callog 플랫폼의 광고 산출물 사전 검수 기능인 **AI 판사(AI Judge)** 도메인에 대한 아키텍처 가이드 및 기술 명세서이다.

AI 판사 기능은 광고 파일을 업로드하면 문서 구조와 텍스트를 추출하고, AI가 광고 문구의 위험도와 수정 필요 여부를 판단하는 기능이다. 이 기능은 단순 파일 업로드가 아니라, `layout-parser`, OCR, `ai-judge`, Kafka, MongoDB, S3, RDB, SSE가 함께 동작하는 비동기 검수 시스템이다.

---

## 1. 도메인 개요

| 구분 | 내용 |
| --- | --- |
| 핵심 목적 | 광고 파일의 문구를 추출하고 AI 기준으로 검수 결과 생성 |
| 입력 | PDF, 이미지 광고 파일, 텍스트 광고 문구 |
| 분석 단계 | layout-parser 문서 구조 분석 -> OCR 텍스트 추출 -> AI 판정 |
| 상태 관리 | RDB `ad_check_job` |
| 상세 결과 저장 | MongoDB `ad_check_analysis_results` |
| 파일 저장 | S3 원본 파일, crop 이미지, 결과 JSON, 썸네일 |
| 실시간 UX | SSE 기반 Job 진행률/완료/실패 이벤트 |
| MSA 통신 | Kafka 기반 app-ai-judge 요청/진행/완료 이벤트 |

AI 판사는 담당자 최종 검수 전에 광고 산출물의 위험 표현을 먼저 식별한다. 사용자는 파일을 업로드한 뒤 검수 진행률을 확인하고, 완료 후 AI가 판단한 위험도, 근거, 수정 제안을 확인할 수 있다. 이후 해당 결과를 바탕으로 PM 담당자에게 최종 승인 요청을 생성할 수 있다.

---

## 2. 전체 아키텍처

```mermaid
flowchart LR
    FE["Frontend<br/>ReviewApprovalView"] --> App["Backend app<br/>AdCheckJobService"]
    App --> RDB["RDB<br/>ad_check_job"]
    App --> KafkaReq["Kafka<br/>ai-judge.requests"]
    KafkaReq --> AI["ai-judge Server"]
    AI --> Layout["layout-parser/OCR<br/>FastAPI"]
    Layout --> Assets["layout assets<br/>crop/result"]
    AI --> S3["S3<br/>original/text/json/thumbnail"]
    AI --> Mongo["MongoDB<br/>analysis detail"]
    AI --> KafkaDone["Kafka<br/>ai-judge.completed"]
    KafkaDone --> App
    App --> SSE["SSE<br/>ad-check events"]
    SSE --> FE
    FE --> Modal["AdCheckDetailModal"]
    Modal --> App
    App --> Mongo
```

---

## 3. 핵심 데이터 흐름

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant App as Backend app
    participant K as Kafka
    participant AI as ai-judge
    participant LP as layout-parser/OCR
    participant S3 as S3
    participant Mongo as MongoDB
    participant SSE as SSE

    FE->>App: 검수 Job 생성
    App->>App: ad_check_job 생성
    App->>K: AI_JUDGE_FILE_CHECK_REQUEST 발행
    App-->>FE: Job ID 반환
    App-->>SSE: ad-check.job.created
    K->>AI: 검수 요청 수신
    AI->>LP: /v1/layout/analyze 호출
    LP-->>AI: pages, blocks, ocr_targets 반환
    AI->>LP: /ocr/jobs 생성 및 결과 조회
    LP-->>AI: OCR 텍스트 반환
    AI->>S3: 원본/텍스트/결과 파일 저장
    AI->>Mongo: 상세 분석 결과 저장
    AI->>K: progress/completed/failed 이벤트 발행
    K->>App: 이벤트 수신
    App->>App: Job 상태/요약 갱신
    App-->>SSE: 진행/완료/실패 이벤트
    FE->>App: Job 상세 조회
    App->>Mongo: 상세 결과 조회
    Mongo-->>FE: 분석 상세 반환
```

---

## 4. aijudge MSA 분리 이유

AI 판사를 MSA로 분리한 핵심 이유는 **요청의 성격이 app의 일반 업무 API와 다르기 때문**이다. app의 캠페인, 권한, 승인 API는 짧은 트랜잭션과 업무 정합성이 중요하다. 반면 AI 검수는 파일 업로드 이후 Layout 분석, OCR, n8n/LLM 호출, S3 저장, MongoDB 저장까지 이어지는 긴 작업이다.

이 흐름을 app 내부에서 모두 처리하면 검수 요청이 많아질수록 app의 요청 스레드와 메모리가 AI 분석 작업에 잠식된다. 또한 OCR 서버나 n8n 장애가 app 전체 장애처럼 보일 수 있다. 그래서 app은 **업무 상태의 소유자**, aijudge는 **분석 실행의 소유자**로 분리했다.

| 분리 기준 | 기존 app에 둘 때의 문제 | aijudge MSA 분리 효과 |
| --- | --- | --- |
| 처리 시간 | OCR, Layout, n8n 호출이 길어 요청 스레드 점유 | Kafka Job으로 비동기화하고 app API 응답성 유지 |
| 장애 격리 | OCR 서버나 n8n 장애가 app 전체 장애처럼 전파 | AI 분석 실패를 Job 실패로 격리 |
| 확장성 | 검수 요청 증가 시 app 전체를 같이 증설해야 함 | `aijudge` consumer 인스턴스만 수평 확장 가능 |
| 기술 의존성 | PDFBox, OCR, Layout Parser, AI Webhook 의존성이 app에 집중 | AI 분석 의존성을 전담 서비스로 격리 |
| 데이터 특성 | AI 결과는 반정형, 대용량, 구조 변경 가능성이 높음 | MongoDB Document와 S3 Artifact 중심 저장 |
| 업무 책임 | 캠페인 권한/승인과 AI 분석 실행 책임이 섞임 | app은 업무 트랜잭션, aijudge는 분석 실행 담당 |

### MSA 분리 의사결정 근거

| 의사결정 | 이유 |
| --- | --- |
| app이 Job과 권한을 소유 | 캠페인 멤버 권한, 업로드 사용자, 최종 승인 요청은 기존 업무 데이터와 강하게 연결되어 있음 |
| aijudge가 분석 실행을 소유 | OCR/Layout/n8n/LLM은 느리고 실패 가능성이 높은 외부 의존성이므로 업무 트랜잭션과 분리해야 함 |
| RDB에는 요약만 저장 | 목록, 진행률, 권한 검증에는 빠른 정형 데이터가 적합함 |
| MongoDB에는 상세 결과 저장 | OCR 결과, 이미지 조각, AI 응답 JSON, 처리 시간처럼 구조가 바뀌는 반정형 데이터에 적합함 |
| S3에는 파일 산출물 저장 | 원본 파일, OCR 텍스트, 추출 이미지, 최종 JSON은 DB보다 Object Storage가 적합함 |

### 분리 구조 선택 이유

AI 판사를 더 작은 서비스로 쪼개는 방법도 가능하다. 예를 들어 Parser Service, OCR Service, Vision Service, Judge Service를 모두 독립 MSA로 만들 수 있다. 하지만 현재 Callog의 목표는 AI 검수 업무를 안정적으로 서비스에 연결하는 것이므로, 서비스 경계를 너무 잘게 나누면 네트워크 호출, 배포 단위, 장애 지점, 이벤트 계약이 과도하게 늘어난다.

그래서 현재 구조에서는 `aijudge`를 **AI 검수 오케스트레이션 서비스**로 두었다. Layout Parser와 OCR은 분석용 하위 인프라 서비스로 호출하되, 사용자에게 보이는 최종 검수 결과와 Job 생명주기는 `app`과 `aijudge` 두 서비스의 계약으로 단순화했다.

| 대안 | 선택하지 않은 이유 |
| --- | --- |
| app 내부에서 모두 처리 | 장시간 AI 처리 때문에 app 응답성, 장애 격리, 확장성이 떨어짐 |
| Parser/OCR/Judge를 모두 별도 도메인 MSA로 분리 | 현재 범위에서는 서비스 수와 이벤트 계약이 과도하게 늘어 운영 복잡도가 커짐 |
| aijudge가 캠페인 권한과 승인까지 소유 | 캠페인/사용자/승인 정합성의 원천이 app에 있으므로 데이터 중복과 권한 불일치 위험이 커짐 |
| app과 aijudge가 DB 트랜잭션을 공유 | 분산 트랜잭션이 필요해지고, AI 분석 실패가 업무 DB 트랜잭션에 직접 영향을 줌 |

### 서비스 책임 경계

```text
app service
 - 사용자 인증 및 캠페인 권한 검증
 - AI 검수 Job 생성 및 상태 관리
 - 검수 결과 요약 저장
 - 담당자 최종 승인/반려 요청 관리
 - SSE/알림/자료실 화면 연결

aijudge service
 - AI 검수 요청 Kafka 수신
 - S3 원본 파일 다운로드
 - PDF/Text/Image 데이터 추출
 - Layout Parser 및 OCR 연동
 - n8n AI 검수 워크플로우 호출
 - MongoDB 상세 분석 문서 저장
 - 진행/완료/실패 Kafka 이벤트 발행
```

이 구조의 의도는 다음 한 문장으로 정리할 수 있다.

```text
app은 "누가 어떤 캠페인에서 어떤 검수를 요청했고 최종 상태가 무엇인가"를 책임지고,
aijudge는 "업로드된 파일을 분석해 AI 검수 근거를 생성하는 과정"을 책임진다.
```

### MSA 내부 Kafka 이벤트 전략

AI Judge에서 Kafka를 사용한 이유는 단순히 서비스 간 통신을 하기 위해서가 아니라, **장시간 AI 분석 작업을 app의 사용자 요청 흐름에서 분리하기 위해서**이다.

HTTP 직접 호출만 사용할 경우 app worker가 aijudge 응답이 끝날 때까지 연결을 유지해야 한다. OCR 작업이 지연되거나 n8n 응답이 늦어지면 app의 처리 스레드가 오래 점유되고, aijudge 장애가 곧바로 사용자 요청 실패로 이어진다. 반면 Kafka를 사용하면 app은 검수 요청 이벤트를 발행한 뒤 Job 상태를 `RUNNING`으로 관리하고, aijudge는 가능한 시점에 메시지를 소비해 분석을 수행할 수 있다.

| Kafka 적용 이유 | 설명 |
| --- | --- |
| 장시간 작업 분리 | OCR/Layout/n8n 처리 시간이 길어도 app API 요청을 오래 붙잡지 않음 |
| 장애 격리 | aijudge 또는 외부 AI 의존성이 불안정해도 app의 캠페인/승인 기능은 유지 |
| 처리량 완충 | 검수 요청이 몰려도 Kafka topic에 대기열을 만들고 aijudge가 처리 가능한 만큼 소비 |
| 진행 상태 이벤트화 | `AI_JUDGE_PROGRESS`로 실제 처리 단계가 app과 프론트에 전달됨 |
| 재시도/복구 기반 | 실패 이벤트, Mongo partial 저장, outbox retry로 후속 복구 가능 |
| 서비스 결합도 감소 | app은 aijudge 내부의 OCR/Layout/n8n 구현을 알 필요 없이 이벤트 계약만 유지 |

#### Redis Queue/RabbitMQ 대신 Kafka를 사용한 이유

AI Judge에서 필요한 것은 단순히 "작업 하나를 큐에 넣고 하나의 worker가 처리하는 구조"만이 아니다. AI 검수는 요청, 진행, 완료, 실패가 모두 의미 있는 Job 생명주기 이벤트이고, 이 이벤트는 이후 알림, 자료실 검색 색인, 통계, 감사 로그 같은 다른 기능에서도 재사용될 수 있다. 그래서 단순 Job Queue보다 이벤트 로그와 consumer 확장에 강한 Kafka를 메시지 브로커로 선택했다.

| 후보 | 적합한 경우 | AI Judge에서의 한계 또는 선택하지 않은 이유 |
| --- | --- | --- |
| Redis Queue | 단순하고 가벼운 비동기 작업 처리 | 메시지 이력 보관, 재처리, consumer group 기반 확장, 여러 후속 consumer 연동에는 상대적으로 약함 |
| RabbitMQ | 작업 큐, 라우팅, ack/retry 중심 처리 | 단일 작업 처리에는 적합하지만 이벤트를 로그처럼 보관하고 여러 서비스가 독립적으로 재소비하는 구조는 Kafka가 더 자연스러움 |
| Kafka | 이벤트 로그 보관, 대량 처리, consumer group, 재처리, 다중 consumer 확장 | 초기 설정과 운영 복잡도는 있지만 AI 검수 이벤트 확장성에 적합 |

특히 AI Judge에서는 `AI_JUDGE_COMPLETED` 이벤트가 단순히 app의 Job 상태 갱신에만 쓰이지 않는다. 이후에는 같은 이벤트를 기반으로 사용자 알림, 캠페인 자료실 색인, 검수 통계, AI 품질 분석, 감사 로그 적재 같은 consumer를 추가할 수 있다. Kafka는 하나의 topic 이벤트를 여러 consumer group이 독립적으로 읽을 수 있으므로, 후속 기능이 늘어나도 기존 app-aijudge 계약을 크게 흔들지 않고 확장할 수 있다.

또한 AI 검수는 OCR/n8n 처리 속도가 일정하지 않아 순간적으로 요청이 몰릴 수 있다. Kafka는 topic partition에 backlog를 쌓아두고, aijudge가 처리 가능한 속도에 맞춰 메시지를 소비하게 한다. 즉 Kafka는 트래픽이 순간적으로 몰렸을 때 app과 aijudge 사이에서 완충 장치 역할을 하며, app 서버가 모든 분석 요청을 직접 붙잡고 기다리는 상황을 줄여준다.

#### 요청/완료 중심 토픽 설계 이유

Kafka 토픽을 OCR 시작, Layout 완료, n8n 호출, Mongo 저장처럼 세부 단계별로 모두 나누지 않았다. 그 이유는 AI Judge의 세부 분석 단계가 외부 사용자나 app의 핵심 업무 계약이 아니라 `aijudge` 내부 실행 절차이기 때문이다.

현재 app이 알아야 하는 것은 다음 세 가지이다.

- 검수 요청이 접수되었는가
- 지금 어느 큰 단계까지 진행되었는가
- 최종 결과가 성공인지 실패인지

따라서 토픽은 `ai-judge.requests`와 `ai-judge.completed`를 중심으로 단순화하고, 진행 단계는 `AI_JUDGE_PROGRESS` 이벤트 타입으로 표현했다. 이렇게 하면 Kafka 계약은 단순하게 유지하면서도 프론트엔드에는 충분한 진행률 정보를 제공할 수 있다.

#### Kafka 이벤트 전략

| Topic | Producer | Consumer | Key | 역할 |
| --- | --- | --- | --- | --- |
| `ai-judge.requests` | app | aijudge | `jobId` | 파일 검수 요청 전달 |
| `ai-judge.completed` | aijudge | app | `analysisJobId(=jobId)` | 진행률, 완료, 실패 이벤트 회신 |
| `ad-check.result-events` | app outbox | 후속 소비자 | `jobId` | 상세 저장/요약 생성/결과 준비 후속 이벤트 |

#### Consumer Group

| Consumer | Group ID | 의미 |
| --- | --- | --- |
| aijudge request listener | `ai-judge-file-check` | 여러 aijudge 인스턴스가 Job을 나누어 처리 |
| app result listener | `callog-app-ai-judge` | 완료/실패/진행 이벤트를 app이 수신 |

같은 consumer group 안에서는 하나의 메시지를 한 인스턴스만 처리한다. 따라서 aijudge 인스턴스를 늘리면 검수 Job 처리량을 늘릴 수 있다.

#### Kafka key를 Job 기준으로 잡은 이유

AI 검수는 같은 파일 Job에 대해 진행 이벤트와 완료 이벤트가 순서대로 도착해야 한다. 현재 app에서 요청 이벤트를 발행할 때 Kafka record key는 `jobId`이고, payload의 `analysisJobId`도 같은 `jobId`로 세팅한다. 이후 aijudge가 진행/완료/실패 이벤트를 발행할 때는 `analysisJobId`를 key로 사용한다. 즉 key를 두 개 사용하는 것이 아니라, 요청과 결과 이벤트의 기준 ID를 같은 Job ID로 맞추는 구조이다.

- 같은 Job 기준 key를 사용하므로 관련 이벤트가 같은 파티션 기준으로 처리되어 순서 보존 가능성이 높아진다.
- 여러 aijudge 인스턴스가 있어도 하나의 요청 메시지는 하나의 consumer 인스턴스만 처리한다.
- app은 `context.adCheckJobId`로 RDB Job을 찾아 정확한 상태만 갱신할 수 있다.

#### 주요 이벤트

##### 요청 이벤트: `AI_JUDGE_FILE_CHECK_REQUEST`

```json
{
  "eventId": "event-uuid",
  "eventType": "AI_JUDGE_FILE_CHECK_REQUEST",
  "occurredAt": "2026-05-28T00:00:00Z",
  "jobId": "ai-judge-job-id",
  "analysisJobId": "ai-judge-job-id",
  "fileName": "campaign-banner.pdf",
  "fileObjectKey": "adcheck/original/...",
  "fileContentType": "application/pdf",
  "fileSize": 204800,
  "context": {
    "adCheckJobId": "ai-judge-job-id",
    "adCheckProgressToken": "progress-token",
    "campaignId": "CAMP-2026-0091",
    "requesterUserIdx": 12,
    "requesterLoginId": "partner01"
  }
}
```

##### 진행 이벤트: `AI_JUDGE_PROGRESS`

```json
{
  "eventId": "event-uuid",
  "eventType": "AI_JUDGE_PROGRESS",
  "occurredAt": "2026-05-28T00:00:00Z",
  "analysisJobId": "ai-judge-job-id",
  "step": "DATA_EXTRACTION",
  "context": {
    "adCheckJobId": "ai-judge-job-id",
    "adCheckProgressToken": "progress-token"
  }
}
```

##### 완료 이벤트: `AI_JUDGE_COMPLETED`

```json
{
  "eventId": "event-uuid",
  "eventType": "AI_JUDGE_COMPLETED",
  "occurredAt": "2026-05-28T00:00:00Z",
  "analysisJobId": "ai-judge-job-id",
  "analysisObjectPrefix": "adcheck/2026/05/28/...",
  "fileName": "campaign-banner.pdf",
  "fileObjectKey": "adcheck/original/...",
  "aiStatus": "warning",
  "law": "표시광고법",
  "violationText": "최대 효과 보장",
  "reason": "효과를 보장하는 표현은 과장 광고로 판단될 수 있습니다.",
  "suggestion": "개인에 따라 효과가 다를 수 있다는 표현으로 완화하세요.",
  "verdictLevel": 3,
  "extractionMode": "pdf_layout_ocr",
  "finalResultObjectKey": "adcheck/final/result.json",
  "context": {
    "adCheckJobId": "ai-judge-job-id",
    "campaignId": "CAMP-2026-0091"
  }
}
```

#### 장애 처리 및 멱등성 전략

| 전략 | 설명 |
| --- | --- |
| Kafka key 전략 | 요청과 결과 이벤트의 key를 Job 기준으로 맞춰 동일 Job 이벤트 순서를 보존 |
| Progress token | app이 발급한 `adCheckProgressToken`으로 progress callback 위조/오염 방지 |
| MongoDB upsert | `analysisJobId`를 `_id`로 사용해 같은 분석 결과를 여러 번 받아도 같은 문서를 갱신 |
| RDB terminal guard | `SUCCEEDED`, `FAILED`, `CANCELED` 같은 terminal 상태 Job은 중복 이벤트로 다시 처리하지 않음 |
| Outbox 보강 | app은 결과 저장 후 `ad_check_outbox_event`에 후속 이벤트를 남기고 `ad-check.result-events`로 발행 가능 |

AI Judge 현재 구현은 `AI_JUDGE_FAILED`와 outbox retry 중심으로 실패를 처리한다. 운영 안정성을 더 높이려면 `ai-judge.requests.dlq`, `ai-judge.completed.dlq`를 추가해 역직렬화 실패 원문을 격리하는 확장이 적합하다.

---

## 5. 주요 구현 구조

### Frontend

| 구현 위치 | 역할 |
| --- | --- |
| `frontend/src/views/ReviewApprovalView.vue` | AI 검수 요청, Job 진행 상태 표시, 검수 결과 목록, 승인 요청 |
| `frontend/src/stores/adCheckJobs.js` | Job 목록, active Job, 폴링, SSE 이벤트 반영, 상세 조회 상태 관리 |
| `frontend/src/api/adcheck/index.js` | 검수 Job 생성/조회/상세/취소/삭제 API 호출 |
| `frontend/src/components/adcheck/AdCheckJobProgress.vue` | 페이지 내부 진행률 UI |
| `frontend/src/components/adcheck/AdCheckFloatingProgress.vue` | 다른 화면에서도 보이는 전역 진행 패널 |
| `frontend/src/components/adcheck/AdCheckDetailModal.vue` | AI 검수 결과 상세 모달 |
| `frontend/src/components/campaign/CampaignLibraryTab.vue` | 캠페인 자료실에서 검수 결과 조회 |

### Backend app

| 구현 위치 | 역할 |
| --- | --- |
| `AdCheckController` | 검수 Job 생성/조회/상세/취소/삭제 API 제공 |
| `AdCheckJobService` | Job 상태 관리, Kafka 요청 발행, 완료/실패 처리, SSE 이벤트 발행 |
| `AdCheckJobRepository` | RDB `ad_check_job` 조회/저장 |
| `AiJudgeKafkaRequestPublisher` | ai-judge 요청 Kafka 이벤트 발행 |
| `AiJudgeKafkaEventListener` | ai-judge 진행/완료/실패 이벤트 수신 |
| `AdCheckAnalysisMongoStorageService` | MongoDB 상세 결과 저장/조회 |
| `AdReviewRequestService` | AI 검수 완료 자료를 최종 승인 요청으로 전환 |
| `NotificationService` | 검수 완료/실패/검토 필요 알림 생성 |
| `AdCheckOutboxPublisher` | 결과 저장 후 후속 Kafka 이벤트 발행 |

### ai-judge

| 구현 위치 | 역할 |
| --- | --- |
| `AiJudgeController` | 텍스트/파일 검수 요청 진입점 |
| `AiJudgeKafkaRequestListener` | `ai-judge.requests` 요청 이벤트 수신 |
| `AiJudgeFileCheckService` | 파일 저장, 텍스트 추출, AI 판정, 결과 저장, Kafka 이벤트 발행 |
| `TextExtractorService` | layout-parser와 OCR 서버 호출 |
| `AdCheckFileStorageService` | S3 원본/텍스트/결과 파일 저장 |
| `AdCheckAnalysisMongoStorageService` | MongoDB 분석 상세 저장 |
| `AiJudgeKafkaEventPublisher` | 진행/완료/실패 이벤트 발행 |

### layout-parser/OCR

| 구현 위치 | 역할 |
| --- | --- |
| `layout-parser-ocr/app/main.py` | FastAPI 서버, layout API, OCR router 연결 |
| `/v1/layout/analyze` | 문서 레이아웃 분석 |
| `/v1/layout/jobs` | 비동기 layout 분석 Job |
| `/ocr` | 동기 OCR |
| `/ocr/jobs` | 비동기 OCR Job |
| `layout-parser-ocr/app/ocr_engine.py` | OCR 처리, Queue, 리소스 guard |

---

## 6. Job 상태와 단계

| 상태 | 의미 |
| --- | --- |
| `QUEUED` | 검수 요청 접수 후 대기 |
| `RUNNING` | 검수 진행 중 |
| `SUCCEEDED` | 검수 결과 저장 완료 |
| `FAILED` | 검수 실패 |
| `CANCELED` | 사용자가 작업 취소 |

| 단계 | 사용자 화면 의미 | 진행률 |
| --- | --- | ---: |
| `QUEUED` | 작업 시작 대기 | 5 |
| `DATA_EXTRACTION` | layout-parser/OCR로 데이터 추출 중 | 20 |
| `DATA_ANALYSIS` | AI가 추출 텍스트를 분석 중 | 35 |
| `RESULT_BUILDING` | 결과 저장 및 응답 구성 중 | 95 |
| `COMPLETED` | 상세 결과 조회 가능 | 100 |
| `FAILED` | 오류 확인 필요 | 0 |

초기에는 시간 기반 progress처럼 보이게 만들 수도 있었지만, 실제 처리 단계와 UI가 어긋날 수 있다. 현재 구조에서는 aijudge가 실제 처리 지점에서 `AI_JUDGE_PROGRESS`를 발행하고, app이 해당 이벤트를 받아 RDB와 SSE를 갱신한다.

---

## 7. MongoDB 도입 이유

AI 판사 기능에서 MongoDB를 도입한 이유는 데이터 추출 과정에서 나오는 결과가 정형 테이블로 고정하기 어려운 비정형 데이터이기 때문이다.

layout-parser는 페이지별 block, crop 이미지, `ocr_targets`, 문서 구조 정보를 만든다. OCR은 target별 텍스트와 인식 결과를 만든다. AI 판정은 요약, 법령, 위험 문구, 수정 제안, 판단 단계, 오류 정보처럼 계속 확장될 수 있는 JSON 구조를 만든다.

이 모든 데이터를 RDB 컬럼으로 만들면 테이블이 과도하게 복잡해지고, AI 응답 구조가 조금만 바뀌어도 스키마 변경이 필요하다. 그래서 RDB와 MongoDB의 역할을 분리했다.

| 저장소 | 저장 데이터 | 사용 목적 |
| --- | --- | --- |
| RDB `ad_check_job` | Job ID, 캠페인, 요청자, 상태, 진행률, 판정 단계, 요약 메시지 | 목록 조회, 권한 판단, 진행 상태 관리 |
| MongoDB `ad_check_analysis_results` | 추출 텍스트, 문서 구조, OCR target 결과, AI 상세 판정, 오류 상세, 처리 시간 | 상세 모달, 검수 근거, 비정형 분석 결과 보존 |
| S3 | 원본 파일, crop 이미지, 썸네일, 결과 JSON | 대용량 파일과 산출물 보관 |

### MongoDB Document 예시

```json
{
  "_id": "ai-judge-job-id",
  "jobId": "ai-judge-job-id",
  "analysisJobId": "ai-judge-job-id",
  "analysisObjectPrefix": "adcheck/2026/05/28/...",
  "originalFileKey": "adcheck/original/campaign-banner.pdf",
  "originalFileName": "campaign-banner.pdf",
  "file": {
    "name": "campaign-banner.pdf",
    "objectKey": "adcheck/original/campaign-banner.pdf",
    "contentType": "application/pdf",
    "size": 204800
  },
  "artifacts": {
    "extractedTextObjectKey": "adcheck/ocr/extracted-text.txt",
    "aiResultObjectKey": "adcheck/ai/result.json",
    "finalResultObjectKey": "adcheck/final/result.json",
    "images": []
  },
  "documentStructureResult": {
    "extractionMode": "pdf_layout_ocr",
    "layoutMillis": 350,
    "extractedImageCount": 2
  },
  "recognizedTextResult": {
    "extractedText": "최대 효과 보장...",
    "extractionMode": "pdf_layout_ocr"
  },
  "result": {
    "status": "warning",
    "law": "표시광고법",
    "violationText": "최대 효과 보장",
    "reason": "효과를 보장하는 표현은 과장 광고로 판단될 수 있습니다.",
    "suggestion": "표현을 완화하세요.",
    "verdictLevel": 3
  },
  "processingTimes": {
    "textExtractionMillis": 120,
    "layoutMillis": 350,
    "ocrMillis": 1800,
    "aiAnalysisMillis": 9000,
    "totalMillis": 11400
  },
  "context": {
    "campaignId": "CAMP-2026-0091",
    "requesterUserIdx": 12,
    "requesterLoginId": "partner01"
  }
}
```

### 정리

RDB는 "검수 작업의 현재 상태"를 담당하고, MongoDB는 "파일에서 추출된 비정형 상세 결과"를 담당한다. 이 구조 덕분에 AI 응답 필드가 추가되거나 layout-parser 결과 구조가 확장되어도 RDB 스키마를 매번 변경하지 않고 상세 결과를 저장할 수 있다.

---

## 8. 구현 중 겪은 문제와 해결

| 문제 | 고민한 지점 | 해결 방법 |
| --- | --- | --- |
| 파일 분석 시간이 길어 사용자가 진행 상태를 알 수 없음 | 단순 로딩으로 둘지, 실제 단계와 연결할지 고민 | `ad_check_job`에 상태/단계/진행률을 저장하고 SSE로 실시간 표시 |
| 시간 기반 진행률이 실제 처리와 어긋남 | 보기 좋은 progress와 정확한 progress 중 무엇을 우선할지 고민 | ai-judge의 실제 처리 지점에서 progress 이벤트를 발행 |
| app이 ai-judge를 직접 호출하면 결합도가 높음 | HTTP direct 호출과 Kafka 비동기 구조 중 선택 필요 | Kafka 요청/완료 이벤트 기반으로 MSA 경계를 분리 |
| aijudge 직행 업로드와 `ad_check_job` 흐름이 따로 놀 수 있음 | 파일은 aijudge로 보내면서도 화면 기준은 Job으로 맞춰야 함 | `POST /ad/check/jobs`로 먼저 Job row를 만들고 context를 aijudge에 전달 |
| AI 응답은 왔지만 Mongo 상세 저장 실패 시 결과를 볼 수 없음 | 완료 기준을 AI 응답 수신으로 볼지 저장 완료로 볼지 고민 | Mongo 상세 저장과 RDB 요약 저장이 끝난 뒤 완료 알림 생성 |
| 캠페인 자료실이 수동 검수 요청 목록을 조회해 AI 검수 결과와 불일치 | 자료실의 기준 데이터를 무엇으로 볼지 고민 | 자료실도 `ad_check_job` 목록과 Mongo 상세 결과를 기준으로 변경 |
| OCR이 한 이미지에 여러 후보를 돌려 리소스 부담이 큼 | 정확도와 속도 사이 균형 필요 | 기본 OCR 전략을 `first`로 조정하고 필요 시 `auto/all` 선택 가능하게 유지 |
| OCR burst 요청이 서버를 불안정하게 함 | 요청을 거절할지 대기열을 둘지 고민 | 동시성 guard와 `/ocr/jobs` bounded queue 추가 |
| layout/OCR 서버 보안 적용 필요 | app과 ai-judge 중 어느 쪽에서 API key를 강제할지 고민 | 실제 분석 서버 호출 주체인 ai-judge는 key 필수, app은 호출 시점 검증으로 조정 |

---

## 9. layout-parser/OCR 확장성

| 확장 영역 | 확장 방향 |
| --- | --- |
| layout 모델 | 광고 소재에 특화된 자체 학습 모델로 교체 가능 |
| 영역 유형 | 텍스트 외 표, 이미지, 차트, 가격표, CTA 영역 분석으로 확장 가능 |
| OCR 엔진 | PaddleOCR 외 Tesseract, EasyOCR, Cloud Vision 등으로 다중화 가능 |
| OCR Queue | 현재 in-process bounded queue와 단일 worker 중심 구조에서 Redis, RabbitMQ, Kafka 같은 외부 Queue 또는 다중 OCR worker/replica 구조로 확장 가능 |
| 언어팩 | 한국어/영어 외 일본어, 중국어 등 다국어 광고 소재 분석으로 확장 가능 |
| API 버전 | `/v1` 유지 후 응답 구조가 바뀌면 `/v2`로 확장 가능 |
| GPU 분리 | layout 분석 또는 OCR만 GPU 서버로 분리 가능 |

---

## 10. 자료실 확장성

AI 판사 기능의 결과는 캠페인 자료실로 연결된다. 현재는 AI 검수 결과를 중심으로 보여주지만, 구조상 다른 자료 유형으로 확장할 수 있다.

| 확장 항목 | 설명 |
| --- | --- |
| 자료 유형 확장 | 계약서, 제안서, 캠페인 산출물, 최종 납품물, 승인 문서 추가 가능 |
| 버전 관리 | 같은 광고 소재를 수정 후 재검수한 이력을 버전으로 묶을 수 있음 |
| 검색 고도화 | RDB 요약 검색에서 MongoDB text index 또는 OpenSearch로 확장 가능 |
| 승인 이력 연결 | AI 검수 결과와 PM 최종 승인/반려 이력을 같은 자료 상세에서 확인 가능 |
| 권한 확장 | 업로더, 캠페인 멤버, PM, 관리자, 외부 파트너 권한으로 확장 가능 |
| 보관 정책 | S3 lifecycle 또는 archive 상태를 사용해 장기 보관 정책 적용 가능 |

---

## 11. 정리

AI 판사 기능의 핵심은 역할 분리다. app 서버는 사용자 요청, Job 상태, 알림, 승인 요청을 담당하고, ai-judge는 분석 수행을 담당한다. layout-parser/OCR 서버는 문서에서 텍스트를 추출하는 전문 분석 서버로 분리했다. 저장소도 RDB, MongoDB, S3로 역할을 나누어 상태 관리, 비정형 상세 결과, 파일 산출물을 각각 책임지게 했다.

```text
업무 상태와 권한은 app의 MariaDB에 유지한다.
무겁고 실패 가능성이 높은 AI 분석은 aijudge MSA로 분리한다.
분석 산출물은 S3에 저장한다.
반정형 상세 결과는 MongoDB 문서로 저장한다.
진행률과 완료 결과는 Kafka/SSE로 사용자에게 전달한다.
최종 승인/반려는 app의 검수 요청 도메인에서 관리한다.
```

이 구조 덕분에 향후 자료실 확장, layout 모델 교체, OCR Queue 외부화, AI 응답 필드 확장, 검수 결과 버전 관리 같은 기능을 추가하더라도 기존 구조를 크게 흔들지 않고 확장할 수 있다.
