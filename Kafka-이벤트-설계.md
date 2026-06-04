# Kafka 이벤트 설계

> Kafka는 Callog에서 오래 걸리는 AI 검수와 매칭 평가를 API 요청 흐름에서 분리하는 비동기 연결층입니다.

## 1. 이벤트 맵

```mermaid
flowchart LR
    subgraph "App Service"
        AppEval["EvaluationKafkaProducer / Consumer"]
        AppAi["AiJudgeKafkaRequestPublisher"]
        AppAiListener["AiJudgeKafkaEventListener"]
        Outbox["AdCheckOutboxPublisher"]
    end

    subgraph "Kafka Topics"
        T1["evaluation.start"]
        T2["evaluation.start-reply"]
        T3["evaluation.collect"]
        T4["evaluation.completed"]
        T5["evaluation.failed"]
        T6["evaluation.start.dlq"]
        T7["evaluation.collect.dlq"]
        T8["ai-judge.requests"]
        T9["ai-judge.completed"]
        T10["ad-check.result-events"]
    end

    subgraph "Matching Evaluation"
        EvProd["EvaluationKafkaProducer"]
        EvCons["EvaluationKafkaConsumer"]
    end

    subgraph "AI Judge"
        AiReq["AiJudgeKafkaRequestListener"]
        AiPub["AiJudgeKafkaEventPublisher"]
    end

    EvProd --> T1 --> AppEval
    AppEval --> T2 --> EvCons
    AppEval --> T3 --> EvCons
    EvProd --> T4
    EvProd --> T5
    EvProd --> T6
    EvProd --> T7
    AppAi --> T8 --> AiReq
    AiPub --> T9 --> AppAiListener
    Outbox --> T10
```

## 2. 매칭 평가 이벤트 흐름

```mermaid
sequenceDiagram
    participant EV as Matching Evaluation
    participant K as Kafka
    participant APP as App
    participant N8N as n8n
    participant M as MongoDB

    EV->>K: evaluation.start
    Note over EV,K: key = campaignPublicId
    K->>APP: EvaluationStartRequestedEvent
    APP->>APP: 캠페인, 혜택, 목표 데이터 조립
    APP->>K: evaluation.start-reply
    K->>EV: StartEvaluation DTO
    EV->>N8N: 평가 워크플로 실행
    APP->>K: evaluation.collect
    K->>EV: EvaluationCollectRequestedEvent
    EV->>M: EvaluationDocument 저장
    EV->>K: evaluation.completed
```

## 3. AI 검수 이벤트 흐름

```mermaid
sequenceDiagram
    participant APP as App
    participant S3 as S3
    participant K as Kafka
    participant AI as AI Judge
    participant OCR as OCR/Layout
    participant N8N as n8n

    APP->>S3: 검수 파일 저장
    APP->>K: ai-judge.requests
    Note over APP,K: eventType = AI_JUDGE_FILE_CHECK_REQUEST
    K->>AI: 파일 검수 요청 소비
    AI->>S3: fileObjectKey 기반 다운로드
    AI->>OCR: 문서 텍스트/레이아웃 추출
    AI->>N8N: 검수 자동화 호출
    AI->>K: AI_JUDGE_PROGRESS
    AI->>K: AI_JUDGE_COMPLETED 또는 AI_JUDGE_FAILED
    K->>APP: ai-judge.completed 소비
```

## 4. Topic 설계

```mermaid
flowchart TB
    subgraph "Evaluation Topics"
        E1["evaluation.start\n평가 입력 데이터 요청"]
        E2["evaluation.start-reply\nApp이 조립한 정적 입력"]
        E3["evaluation.collect\nn8n 결과 수집 요청"]
        E4["evaluation.completed\n결과 저장 완료"]
        E5["evaluation.failed\n평가 실패"]
        E6["evaluation.start.dlq\nstart 역직렬화/처리 실패"]
        E7["evaluation.collect.dlq\ncollect 역직렬화/처리 실패"]
    end

    subgraph "AI Judge Topics"
        A1["ai-judge.requests\n파일 검수 요청"]
        A2["ai-judge.completed\n진행/완료/실패 통합"]
    end

    subgraph "Outbox Topics"
        O1["ad-check.result-events\nDB Outbox 기반 결과 이벤트"]
    end
```

## 5. 이벤트 키 전략

```mermaid
flowchart LR
    K1["campaignPublicId"] --> P1["같은 캠페인 평가 이벤트 순서 보장"]
    K2["sessionId / uuid"] --> P2["평가 결과 수집 단위 추적"]
    K3["analysisJobId / jobId"] --> P3["AI 검수 진행률, 완료, 실패 묶음"]
    K4["aggregateId"] --> P4["Outbox 이벤트 재시도 기준"]
```

## 6. AI Judge Payload 구조

```mermaid
classDiagram
    class AI_JUDGE_FILE_CHECK_REQUEST {
        eventId
        eventType
        occurredAt
        jobId
        analysisJobId
        fileName
        fileObjectKey
        fileBase64
        fileContentType
        fileSize
        context
    }

    class AI_JUDGE_PROGRESS {
        eventId
        eventType
        occurredAt
        analysisJobId
        step
        context
    }

    class AI_JUDGE_COMPLETED {
        eventId
        eventType
        occurredAt
        analysisJobId
        aiStatus
        verdictLevel
        result
        context
    }

    AI_JUDGE_FILE_CHECK_REQUEST --> AI_JUDGE_PROGRESS
    AI_JUDGE_PROGRESS --> AI_JUDGE_COMPLETED
```

## 7. 실패 처리

```mermaid
flowchart TD
    Event["Kafka Message"] --> Parse{"JSON 역직렬화 성공?"}
    Parse -->|No| DLQ["DLQ 발행\nstart.dlq / collect.dlq"]
    Parse -->|Yes| Biz{"비즈니스 처리 성공?"}
    Biz -->|Yes| Done["completed 이벤트 또는 DB 저장"]
    Biz -->|No| Fail["failed 이벤트 또는 markFailed"]

    Fail --> Retry{"재시도 가능?"}
    Retry -->|Yes| Requeue["Outbox 상태 FAILED\n다음 스케줄에서 재발행"]
    Retry -->|No| Alert["운영 로그 / 알림 확인"]
```

## 8. Outbox 패턴

```mermaid
sequenceDiagram
    participant APP as App Transaction
    participant DB as MariaDB
    participant SCH as AdCheckOutboxPublisher
    participant K as Kafka

    APP->>DB: 업무 데이터 변경
    APP->>DB: ad_check_outbox_event PENDING 저장
    SCH->>DB: PENDING / FAILED 상위 50개 조회
    SCH->>K: ad-check.result-events 발행
    alt 발행 성공
        SCH->>DB: status = PUBLISHED
    else 발행 실패
        SCH->>DB: status = FAILED, attemptCount + 1
    end
```

## 9. Consumer Group

```mermaid
flowchart LR
    G1["main-monolithic-group"] --> C1["App\nEvaluationKafkaConsumer"]
    G2["matching-evaluation"] --> C2["Matching Evaluation\nEvaluationKafkaConsumer"]
    G3["ai-judge-file-check"] --> C3["AI Judge\nAiJudgeKafkaRequestListener"]
    G4["callog-app-ai-judge"] --> C4["App\nAiJudgeKafkaEventListener"]
```

## 10. 근거 파일

| 영역 | 파일 |
| --- | --- |
| 매칭 평가 App Producer | `backend/app/src/main/java/org/example/backend/matching/kafka/EvaluationKafkaProducer.java` |
| 매칭 평가 App Consumer | `backend/app/src/main/java/org/example/backend/matching/kafka/EvaluationKafkaConsumer.java` |
| 매칭 평가 MSA Consumer/Producer | `backend/matching-evaluation/src/main/java/org/example/evaluation/kafka/` |
| AI 검수 요청 발행 | `backend/app/src/main/java/org/example/backend/adcheck/event/AiJudgeKafkaRequestPublisher.java` |
| AI 검수 결과 수신 | `backend/app/src/main/java/org/example/backend/adcheck/event/AiJudgeKafkaEventListener.java` |
| AI Judge 요청 수신/결과 발행 | `backend/aijudge/src/main/java/com/example/adcheck/event/`, `backend/aijudge/src/main/java/com/example/adcheck/service/AiJudgeKafkaEventPublisher.java` |
| Outbox 발행 | `backend/app/src/main/java/org/example/backend/adcheck/event/AdCheckOutboxPublisher.java` |

