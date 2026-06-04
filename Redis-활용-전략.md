# Redis 활용 전략

> 현재 Callog의 Redis는 대시보드 성능 개선, 인증 상태 공유, 실시간 알림, 멀티 Pod 동시성 제어를 담당합니다.

## 1. Redis 역할 지도

Redis 기본 개념
<img width="1024" height="1024" alt="redis_basic_flat" src="https://github.com/user-attachments/assets/993958f4-df45-4645-b9bb-ab5983f58b59" />


```mermaid
flowchart LR
    APP["App Service"] --> RC["Redis CacheManager\nGZIP JSON"]
    APP --> STR["StringRedisTemplate"]
    APP --> PUB["Redis Pub/Sub"]
    APP --> LOCK["SET NX + Lua Unlock"]

    RC --> D1["Dashboard Cache"]
    RC --> D2["Campaign / Task / KPI Cache"]
    RC --> D3["Notification Setting Cache"]
    RC --> D4["User Auth Cache"]

    STR --> T1["Refresh Token"]
    STR --> T2["JWT Blacklist"]
    STR --> V1["Dashboard Version Key"]

    PUB --> S1["SSE Event Broadcast"]
    LOCK --> L1["Scheduler Distributed Lock"]
```

## 2. 현재 적용 범위

```mermaid
mindmap
  root((Redis / Valkey))
    Cache
      Dashboard Page
      Dashboard Zones
      Campaign List
      Campaign Member Role
      Campaign KPI
      Task List
      KPI Templates
      Notification Setting
      User Auth
    Token
      Refresh Token
      JWT Blacklist
    PubSub
      SSE Notification
      Calendar Refresh
      My Campaign Refresh
    Lock
      Monthly Snapshot
      Daily Snapshot
      Deadline Notification
    Optimization
      sync=true
      GZIP Serializer
      Read Replica Preferred
      Sentinel
```

## 3. 대시보드 캐시 구조

```mermaid
flowchart TD
    Request["GET /dashboard\ncallerIdx + periodCode"] --> Key["dashboard:page::{callerIdx}:{periodCode}:v{global}:{user}"]
    Key --> Redis{"Redis Hit?"}
    Redis -->|Hit| Return["DashboardPageDto 즉시 반환"]
    Redis -->|Miss| Lock["sync=true\n동일 키 DB 로딩 1개만 허용"]
    Lock --> DB["MariaDB 집계 조회"]
    DB --> Serialize["GenericJackson2Json + GZIP"]
    Serialize --> Save["TTL 2분 저장"]
    Save --> Return

    Change["캠페인/KPI/Task 변경"] --> Ver["cache_ver 증가"]
    Ver --> NewKey["다음 요청부터 새 버전 키 사용"]
```

Cache Stampede
<img width="1024" height="1024" alt="cache_stampede_flat" src="https://github.com/user-attachments/assets/d0f5de83-ce2c-42fd-9cf1-4eb621d1d060" />


## 4. 캐시 TTL

```mermaid
gantt
    title Redis Cache TTL 기준
    dateFormat X
    axisFormat %s
    section 짧은 실시간성
    recent-activity 30초 :0, 30
    review-queue 1분 :0, 60
    task-list 1분 :0, 60
    section 업무 화면
    dashboard-page 2분 :0, 120
    campaign-list 2분 :0, 120
    campaign-member-role 2분 :0, 120
    dashboard-summary 3분 :0, 180
    campaign-kpi 3분 :0, 180
    section 상대적으로 정적
    revenue-yoy 10분 :0, 600
    notification-setting 30분 :0, 1800
    kpi-templates 1시간 :0, 3600
```

## 5. Redis Sentinel / Read Replica

```mermaid
flowchart LR
    APP["App Pod"] --> CF1["redisConnectionFactory\nwrite / string ops"]
    APP --> CF2["cacheRedisConnectionFactory\ncache read"]

    CF1 --> M["Redis Master"]
    CF2 --> RP{"REPLICA_PREFERRED"}
    RP --> R1["Replica 1"]
    RP --> R2["Replica 2"]
    RP -->|fallback| M

    S1["Sentinel 1"] -. monitor .-> M
    S2["Sentinel 2"] -. monitor .-> M
    S3["Sentinel 3"] -. monitor .-> M
```

## 6. 인증 토큰 전략

JWT Blacklist

<img width="1024" height="1024" alt="jwt_blacklist_simple" src="https://github.com/user-attachments/assets/076eb1a3-8585-47b7-a195-123a8cfc688b" />


```mermaid
flowchart TB
    Login["로그인 성공"] --> SaveRefresh["refresh:user:{userId} = token\nrefresh:token:{token} = userId\nTTL 14일"]
    Reissue["토큰 재발급"] --> Lua["Lua Script\n기존 token index 삭제 + 새 token 원자 저장"]
    Logout["로그아웃"] --> Blacklist["jwt:blacklist:{md5(accessToken)} = 1\n남은 만료시간만큼 TTL"]
    Request["API 요청"] --> Check["JwtFilter"]
    Check --> AuthCache["user:auth::{userIdx}\nTTL 60초"]
    Check --> Blacklist
```

## 7. SSE Pub/Sub

SSE Redis MSA 통신

<img width="672" height="555" alt="SSE_REDIS MSA통신방식" src="https://github.com/user-attachments/assets/317628c4-b48a-4a73-b8df-526c55db424c" />


```mermaid
sequenceDiagram
    participant PodA as App Pod A
    participant Redis as Redis Pub/Sub
    participant PodB as App Pod B
    participant Browser as Browser SSE

    PodA->>Redis: PUBLISH sse:events
    Redis-->>PodA: message
    Redis-->>PodB: message
    PodA->>PodA: deliverLocally()
    PodB->>Browser: notification.created / calendar.refresh
```

## 8. 분산락

Distributed Lock

<img width="1024" height="1024" alt="distributed_lock_simple" src="https://github.com/user-attachments/assets/9ee0bd2e-2b4b-47ec-98c5-b81ef0a22905" />


```mermaid
sequenceDiagram
    participant P1 as Pod 1 Scheduler
    participant P2 as Pod 2 Scheduler
    participant R as Redis

    P1->>R: SET lock:snapshot:daily token NX PX
    R-->>P1: OK
    P2->>R: SET lock:snapshot:daily token NX PX
    R-->>P2: FAIL
    P1->>P1: daily snapshot 실행
    P1->>R: Lua unlock\n토큰 일치 시 DEL
```

## 9. 성능 테스트 결과

부하 테스트 조건

<img width="1202" height="504" alt="부하 테스트 조건" src="https://github.com/user-attachments/assets/5b064ff0-4d0b-453d-b640-9171ab6140b5" />


```mermaid
flowchart LR
    subgraph "TPS 개선"
        A["Redis 전\n7.0 TPS"] --> B["Redis 후\n97.3 TPS\n약 13.9배"]
        B --> C["Valkey 최신\n117.4 TPS\n약 16.8배"]
    end
```

```mermaid
flowchart LR
    subgraph "평균 응답시간 감소"
        R1["Redis 전\n11,033ms"] --> R2["Redis 후\n995ms\n약 91.0% 감소"]
        R2 --> R3["Valkey 최신\n787ms\n약 92.9% 감소"]
    end
```

| 구분 | TPS | 평균 응답시간 | 에러 |
| --- | ---: | ---: | ---: |
| Redis 적용 전 | 7.0 | 11,033.33ms | 44 |
| Redis 적용 후 | 97.3 | 995.14ms | 16 |
| Valkey 최신 적용 후 | 117.4 | 787.35ms | 0 |

Redis 적용 전

<img width="1206" height="551" alt="dashboard_redis_적용전" src="https://github.com/user-attachments/assets/e1128427-545d-4061-9404-c9ebde7c690b" />


Redis 적용 후

<img width="1207" height="554" alt="dashboard_redis_적용후(loadAll(), @Evict 적용후)" src="https://github.com/user-attachments/assets/e716acba-b6ef-4456-b5d6-81f315f69f59" />


Valkey 최신 적용 후

<img width="1202" height="554" alt="dashboard_valkey_적용후22(Valkey로 한거임)" src="https://github.com/user-attachments/assets/c2e8c151-6201-48f3-9b4a-078984d518ae" />


## 10. 적용 코드 기준

```mermaid
flowchart LR
    RedisConfig["RedisConfig.java"] --> TTL["캐시별 TTL"]
    RedisConfig --> GZIP["GzipRedisSerializer"]
    RedisConfig --> Replica["ReadFrom.REPLICA_PREFERRED"]
    RedisConfig --> PubSub["RedisMessageListenerContainer"]

    Dashboard["DashboardAggregateService.java"] --> Cacheable["@Cacheable sync=true"]
    Evictor["DashboardCacheEvictor.java"] --> Version["cache_ver 증가"]
    Auth["UserAuthCache.java"] --> UserCache["user:auth"]
    Refresh["RefreshTokenRedisService.java"] --> RefreshKey["refresh:*"]
    Black["JwtBlacklistService.java"] --> BlackKey["jwt:blacklist:*"]
    Lock["RedisLock.java"] --> Scheduler["Snapshot / Deadline Scheduler"]
```

## 11. 운영 전략

```mermaid
flowchart TD
    Deploy["배포"] --> Flush{"GZIP 직렬화 변경 포함?"}
    Flush -->|Yes| FlushDB["기존 비압축 캐시 제거\n또는 짧은 TTL 만료 대기"]
    Flush -->|No| Health["Redis Sentinel 상태 확인"]
    FlushDB --> Health
    Health --> Hit["대시보드 hit ratio 확인"]
    Hit --> Latency["평균 응답시간 확인"]
    Latency --> Error["Redis timeout / pool wait 로그 확인"]
```

## 12. 근거 파일

| 영역 | 파일 |
| --- | --- |
| Redis 설정 | `backend/app/src/main/java/org/example/backend/config/RedisConfig.java` |
| GZIP 직렬화 | `backend/app/src/main/java/org/example/backend/config/GzipRedisSerializer.java` |
| 캐시 이름 | `backend/app/src/main/java/org/example/backend/common/redis/CacheNames.java` |
| 대시보드 캐시 | `backend/app/src/main/java/org/example/backend/dashboard/service/DashboardAggregateService.java` |
| 버전 기반 무효화 | `backend/app/src/main/java/org/example/backend/common/redis/DashboardCacheVersionService.java` |
| 인증 캐시 | `backend/app/src/main/java/org/example/backend/common/redis/UserAuthCache.java` |
| Refresh Token | `backend/app/src/main/java/org/example/backend/user/service/RefreshTokenRedisService.java` |
| JWT Blacklist | `backend/app/src/main/java/org/example/backend/user/service/JwtBlacklistService.java` |
| SSE Pub/Sub | `backend/app/src/main/java/org/example/backend/notification/service/NotificationSseService.java` |
| 성능 테스트 | `C:\Users\Playdata\Desktop\redis 성능 테스트` |
