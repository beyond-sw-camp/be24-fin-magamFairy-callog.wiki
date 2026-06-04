# CI-CD

> 현재 저장소의 Dockerfile, Gradle/Vite 빌드 구조, README의 Jenkins → Docker → Kubernetes 흐름을 기준으로 정리한 GitHub Wiki용 배포 파이프라인 문서입니다.

## 1. 전체 파이프라인

```mermaid
flowchart LR
    Dev["Developer"] --> PR["Feature / sub branch"]
    PR --> GH["GitHub Push"]
    GH --> WH["GitHub Webhook"]
    WH --> Jenkins["Jenkins Pipeline"]

    Jenkins --> Test["Build & Test"]
    Test --> Image["Docker Image Build"]
    Image --> Registry["Container Registry"]
    Registry --> K8S["Kubernetes Deploy"]

    K8S --> Verify["Health Check"]
    Verify --> Switch["Canary / Blue-Green 전환"]
    Switch --> Monitor["Prometheus / Grafana / Jaeger"]
```

## 2. 저장소 기준 빌드 산출물

```mermaid
flowchart TB
    Repo["be24-fin-magamFairy-callog"] --> FE["frontend"]
    Repo --> BE["backend"]
    Repo --> OCR["layout-parser-ocr"]

    FE --> FEInstall["npm install"]
    FEInstall --> FEBuild["npm run build"]
    FEBuild --> FEImage["frontend Dockerfile\nNginx 정적 이미지"]

    BE --> Gradle["./gradlew clean build"]
    Gradle --> AppJar["app/build/libs/*.jar"]
    Gradle --> GwJar["spring-gw/build/libs/*.jar"]
    Gradle --> EurekaJar["eureka/build/libs/*.jar"]
    Gradle --> AiJar["aijudge/build/libs/*.jar"]
    Gradle --> EvalJar["matching-evaluation/build/libs/*.jar"]

    AppJar --> AppImage["callog-app"]
    GwJar --> GwImage["callog-gateway"]
    EurekaJar --> EurekaImage["callog-eureka"]
    AiJar --> AiImage["callog-aijudge"]
    EvalJar --> EvalImage["callog-matching-evaluation"]

    OCR --> OCRImage["callog-document-analysis"]
```

## 3. 이미지 매트릭스

```mermaid
flowchart LR
    I1["callog-frontend\nEXPOSE 80"] --> D1["frontend/Dockerfile"]
    I2["callog-gateway\nEXPOSE 8080"] --> D2["backend/spring-gw/Dockerfile"]
    I3["callog-eureka\nEXPOSE 9090"] --> D3["backend/eureka/Dockerfile"]
    I4["callog-app\nEXPOSE 8083"] --> D4["backend/app/Dockerfile"]
    I5["callog-aijudge\nEXPOSE 8081"] --> D5["backend/aijudge/Dockerfile"]
    I6["callog-matching-evaluation\nEXPOSE 8082"] --> D6["backend/matching-evaluation/Dockerfile"]
    I7["callog-document-analysis\nEXPOSE 8001"] --> D7["layout-parser-ocr/Dockerfile"]
```

## 4. Jenkins Stage 설계

```mermaid
flowchart TD
    S0["Checkout"] --> S1["Detect Changed Area"]
    S1 --> S2{"Frontend 변경?"}
    S1 --> S3{"Backend 변경?"}
    S1 --> S4{"OCR 변경?"}

    S2 -->|Yes| F1["npm install"]
    F1 --> F2["npm run build"]
    F2 --> F3["docker build frontend"]

    S3 -->|Yes| B1["./gradlew clean build"]
    B1 --> B2["docker build app/gateway/eureka/aijudge/evaluation"]

    S4 -->|Yes| O1["docker build document-analysis"]

    F3 --> P["Push Images"]
    B2 --> P
    O1 --> P
    P --> Deploy["kubectl apply / set image"]
    Deploy --> Verify["Health Check"]
```

## 5. 권장 배포 순서

```mermaid
flowchart TD
    Cfg["ConfigMap / Secret"] --> Infra["외부 인프라 연결 확인\nMariaDB, MongoDB, Redis, Kafka, S3, n8n"]
    Infra --> Eureka["Eureka"]
    Eureka --> Services["App / AI Judge / Matching Evaluation"]
    Services --> OCR["Document Analysis / OCR"]
    OCR --> Gateway["Spring Gateway"]
    Gateway --> Frontend["Frontend"]
    Frontend --> Ingress["Ingress / LoadBalancer"]
    Ingress --> Smoke["Smoke Test"]
```

## 6. Frontend Canary

```mermaid
flowchart LR
    Users["사용자 트래픽"] --> Router["Ingress / Nginx"]
    Router -->|90%| Stable["frontend stable"]
    Router -->|10%| Canary["frontend canary"]
    Canary --> Check{"오류율 / 화면 / API 정상?"}
    Check -->|정상| More["30% -> 50% -> 100%"]
    Check -->|비정상| Rollback["canary 0%"]
```

## 7. Backend Blue/Green

```mermaid
flowchart LR
    Service["K8s Service"] --> Blue["Blue\n현재 운영 버전"]
    Green["Green\n신규 버전"] --> Health["/actuator/health"]
    Health --> Manual{"운영자 수동 승인"}
    Manual -->|승인| Switch["Service selector 전환"]
    Switch --> Green
    Manual -->|반려| Keep["Blue 유지"]
```

## 8. 검증 게이트

```mermaid
flowchart TD
    Build["Build 완료"] --> Unit["Unit Test"]
    Unit --> ImageScan["Image Build 확인"]
    ImageScan --> Pod["Pod Ready"]
    Pod --> Actuator["Actuator Health UP"]
    Actuator --> Eureka["Eureka 등록 확인"]
    Eureka --> Api["Gateway Routing 확인"]
    Api --> Smoke["로그인 / 대시보드 / AI 검수 / 매칭 평가"]
    Smoke --> Traffic["트래픽 전환"]
```

## 9. 롤백 흐름

```mermaid
flowchart TD
    Alert["배포 후 오류 감지"] --> Type{"영향 범위"}
    Type -->|Frontend| F["Canary 비율 0% 또는 이전 이미지 태그 복구"]
    Type -->|Backend| B["Blue selector로 복귀"]
    Type -->|DB/Infra| I["신규 트래픽 차단 후 Secret/ConfigMap/Network 확인"]
    F --> Verify["복구 확인"]
    B --> Verify
    I --> Verify
```

## 10. 운영자가 남길 배포 기록

```mermaid
flowchart LR
    Commit["Git Commit"] --> Tag["Image Tag"]
    Tag --> Env["Environment"]
    Env --> Changes["Change Summary"]
    Changes --> Check["Health / Smoke Result"]
    Check --> Rollback["Rollback Image"]
```

## 11. 현재 저장소 기준 참고

| 항목 | 현재 상태 |
| --- | --- |
| 프론트 빌드 | `frontend/package.json`의 `npm run build` |
| 백엔드 빌드 | `backend/gradlew` 멀티 모듈 빌드 |
| Dockerfile | 프론트 1개, 백엔드 모듈별 5개, OCR 2개 |
| Jenkins 파일 | `cicd/JenkinsFile_Front`는 현재 placeholder 수준 |
| README 배포 전략 | Jenkins Webhook → Docker 이미지 → Kubernetes, Frontend Canary, Backend Blue/Green |

## 12. 근거 파일

| 영역 | 파일 |
| --- | --- |
| 프론트 빌드 | `frontend/package.json`, `frontend/Dockerfile` |
| 백엔드 빌드 | `backend/build.gradle`, `backend/settings.gradle`, `backend/*/Dockerfile` |
| OCR 빌드 | `layout-parser-ocr/Dockerfile`, `layout-parser-ocr/docker-compose.yml` |
| 배포 전략 설명 | `README.md`, `frontend/README.md`, `backend/README.md` |
| CI/CD 폴더 | `cicd/JenkinsFile_Front` |

