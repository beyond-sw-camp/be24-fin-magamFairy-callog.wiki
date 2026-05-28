## 1. 도메인 개요

AI 판사 기능은 광고 파일을 업로드하면 문서 구조와 텍스트를 추출하고, AI가 광고 문구의 위험도와 수정 필요 여부를 판단하는 기능이다. 이 기능은 단순 파일 업로드가 아니라, layout-parser, OCR, ai-judge, Kafka, MongoDB, S3, RDB, SSE가 함께 동작하는 비동기 검수 시스템이다.

| 구분 | 내용 |
| --- | --- |
| 핵심 목적 | 광고 파일의 문구를 추출하고 AI 기준으로 검수 결과 생성 |
| 입력 | PDF, 이미지 광고 파일 |
| 분석 단계 | layout-parser 문서 구조 분석 -> OCR 텍스트 추출 -> AI 판정 |
| 상태 관리 | RDB `ad_check_job` |
| 상세 결과 저장 | MongoDB `ad_check_analysis_results` |
| 파일 저장 | S3 원본 파일, crop 이미지, 결과 JSON, 썸네일 |
| 실시간 UX | SSE 기반 Job 진행률/완료/실패 이벤트 |
| MSA 통신 | Kafka 기반 app-ai-judge 요청/진행/완료 이벤트 |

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

## 4. 주요 구현 구조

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

### ai-judge

| 구현 위치 | 역할 |
| --- | --- |
| `AiJudgeController` | 파일 검수 요청 진입점 |
| `AiJudgeFileCheckService` | 파일 저장, 텍스트 추출, AI 판정, 결과 저장, Kafka 이벤트 발행 |
| `TextExtractorService` | layout-parser와 OCR 서버 호출 |
| `AdCheckFileStorageService` | S3 원본/텍스트/결과 파일 저장 |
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

## 5. Job 상태와 단계

| 상태 | 의미 |
| --- | --- |
| `QUEUED` | 검수 요청 접수 후 대기 |
| `RUNNING` | 검수 진행 중 |
| `SUCCEEDED` | 검수 결과 저장 완료 |
| `FAILED` | 검수 실패 |
| `CANCELED` | 사용자가 작업 취소 |

| 단계 | 사용자 화면 의미 |
| --- | --- |
| `QUEUED` | 작업 시작 대기 |
| `DATA_EXTRACTION` | layout-parser/OCR로 데이터 추출 중 |
| `DATA_ANALYSIS` | AI가 추출 텍스트를 분석 중 |
| `RESULT_BUILDING` | 결과 저장 및 응답 구성 중 |
| `COMPLETED` | 상세 결과 조회 가능 |
| `FAILED` | 오류 확인 필요 |

## 6. MongoDB 도입 이유

AI 판사 기능에서 MongoDB를 도입한 이유는 데이터 추출 과정에서 나오는 결과가 정형 테이블로 고정하기 어려운 비정형 데이터이기 때문이다.

layout-parser는 페이지별 block, crop 이미지, `ocr_targets`, 문서 구조 정보를 만든다. OCR은 target별 텍스트와 인식 결과를 만든다. AI 판정은 요약, 법령, 위험 문구, 수정 제안, 판단 단계, 오류 정보처럼 계속 확장될 수 있는 JSON 구조를 만든다.

이 모든 데이터를 RDB 컬럼으로 만들면 테이블이 과도하게 복잡해지고, AI 응답 구조가 조금만 바뀌어도 스키마 변경이 필요하다. 그래서 RDB와 MongoDB의 역할을 분리했다.

| 저장소 | 저장 데이터 | 사용 목적 |
| --- | --- | --- |
| RDB `ad_check_job` | Job ID, 캠페인, 요청자, 상태, 진행률, 판정 단계, 요약 메시지 | 목록 조회, 권한 판단, 진행 상태 관리 |
| MongoDB `ad_check_analysis_results` | 추출 텍스트, 문서 구조, OCR target 결과, AI 상세 판정, 오류 상세, 처리 시간 | 상세 모달, 검수 근거, 비정형 분석 결과 보존 |
| S3 | 원본 파일, crop 이미지, 썸네일, 결과 JSON | 대용량 파일과 산출물 보관 |

### 정리

RDB는 "검수 작업의 현재 상태"를 담당하고, MongoDB는 "파일에서 추출된 비정형 상세 결과"를 담당한다. 이 구조 덕분에 AI 응답 필드가 추가되거나 layout-parser 결과 구조가 확장되어도 RDB 스키마를 매번 변경하지 않고 상세 결과를 저장할 수 있다.

## 7. 구현 중 겪은 문제와 해결

| 문제 | 고민한 지점 | 해결 방법 |
| --- | --- | --- |
| 파일 분석 시간이 길어 사용자가 진행 상태를 알 수 없음 | 단순 로딩으로 둘지, 실제 단계와 연결할지 고민 | `ad_check_job`에 상태/단계/진행률을 저장하고 SSE로 실시간 표시 |
| 시간 기반 진행률이 실제 처리와 어긋남 | 보기 좋은 progress와 정확한 progress 중 무엇을 우선할지 고민 | ai-judge의 실제 처리 지점에서 progress 이벤트를 발행 |
| app이 ai-judge를 직접 호출하면 결합도가 높음 | HTTP direct 호출과 Kafka 비동기 구조 중 선택 필요 | Kafka 요청/완료 이벤트 기반으로 MSA 경계를 분리 |
| aijudge 직행 업로드와 `ad_check_job` 흐름이 따로 놀 수 있음 | 파일은 aijudge로 보내면서도 화면 기준은 Job으로 맞춰야 함 | `POST /ad/check/jobs/direct`로 먼저 Job row를 만들고 context를 aijudge에 전달 |
| AI 응답은 왔지만 Mongo 상세 저장 실패 시 결과를 볼 수 없음 | 완료 기준을 AI 응답 수신으로 볼지 저장 완료로 볼지 고민 | Mongo 상세 저장과 RDB 요약 저장이 끝난 뒤 완료 알림 생성 |
| 캠페인 자료실이 수동 검수 요청 목록을 조회해 AI 검수 결과와 불일치 | 자료실의 기준 데이터를 무엇으로 볼지 고민 | 자료실도 `ad_check_job` 목록과 Mongo 상세 결과를 기준으로 변경 |
| OCR이 한 이미지에 여러 후보를 돌려 리소스 부담이 큼 | 정확도와 속도 사이 균형 필요 | 기본 OCR 전략을 `first`로 조정하고 필요 시 `auto/all` 선택 가능하게 유지 |
| OCR burst 요청이 서버를 불안정하게 함 | 요청을 거절할지 대기열을 둘지 고민 | 동시성 guard와 `/ocr/jobs` bounded queue 추가 |
| layout/OCR 서버 보안 적용 필요 | app과 ai-judge 중 어느 쪽에서 API key를 강제할지 고민 | 실제 분석 서버 호출 주체인 ai-judge는 key 필수, app은 호출 시점 검증으로 조정 |

## 8. layout-parser/OCR 확장성

| 확장 영역 | 확장 방향 |
| --- | --- |
| layout 모델 | 광고 소재에 특화된 자체 학습 모델로 교체 가능 |
| 영역 유형 | 텍스트 외 표, 이미지, 차트, 가격표, CTA 영역 분석으로 확장 가능 |
| OCR 엔진 | PaddleOCR 외 Tesseract, EasyOCR, Cloud Vision 등으로 다중화 가능 |
| OCR Queue | 현재 in-process queue에서 Redis, RabbitMQ, Kafka 같은 외부 Queue로 확장 가능 |
| 언어팩 | 한국어/영어 외 일본어, 중국어 등 다국어 광고 소재 분석으로 확장 가능 |
| API 버전 | `/v1` 유지 후 응답 구조가 바뀌면 `/v2`로 확장 가능 |
| GPU 분리 | layout 분석 또는 OCR만 GPU 서버로 분리 가능 |

## 9. 자료실 확장성

AI 판사 기능의 결과는 캠페인 자료실로 연결된다. 현재는 AI 검수 결과를 중심으로 보여주지만, 구조상 다른 자료 유형으로 확장할 수 있다.

| 확장 항목 | 설명 |
| --- | --- |
| 자료 유형 확장 | 계약서, 제안서, 캠페인 산출물, 최종 납품물, 승인 문서 추가 가능 |
| 버전 관리 | 같은 광고 소재를 수정 후 재검수한 이력을 버전으로 묶을 수 있음 |
| 검색 고도화 | RDB 요약 검색에서 MongoDB text index 또는 OpenSearch로 확장 가능 |
| 승인 이력 연결 | AI 검수 결과와 PM 최종 승인/반려 이력을 같은 자료 상세에서 확인 가능 |
| 권한 확장 | 업로더, 캠페인 멤버, PM, 관리자, 외부 파트너 권한으로 확장 가능 |
| 보관 정책 | S3 lifecycle 또는 archive 상태를 사용해 장기 보관 정책 적용 가능 |

## 10. 정리

AI 판사 기능의 핵심은 역할 분리다. app 서버는 사용자 요청, Job 상태, 알림, 승인 요청을 담당하고, ai-judge는 분석 수행을 담당한다. layout-parser/OCR 서버는 문서에서 텍스트를 추출하는 전문 분석 서버로 분리했다. 저장소도 RDB, MongoDB, S3로 역할을 나누어 상태 관리, 비정형 상세 결과, 파일 산출물을 각각 책임지게 했다.

이 구조 덕분에 향후 자료실 확장, layout 모델 교체, OCR Queue 외부화, AI 응답 필드 확장, 검수 결과 버전 관리 같은 기능을 추가하더라도 기존 구조를 크게 흔들지 않고 확장할 수 있다.

