# 📦 App 모듈 (Monolithic Core) 시스템 명세서

**`app`** 모듈은 캘로그(Callog) 서비스의 중심이 되는 메인 백엔드 애플리케이션입니다. 마이크로서비스(MSA)로 분리된 AI 검수(`aijudge`)와 매칭 평가(`matching-evaluation`)를 제외한 플랫폼의 모든 핵심 비즈니스 로직과 기준(Master) 데이터 관리를 담당합니다.

---

## 목차

1. [모듈 개요](#1-모듈-개요)
2. [기술 스택](#2-기술-스택)
3. [도메인 모델 (ERD 개요)](#3-도메인-모델-erd-개요)
4. [Redis 캐시 핵심 역할 요약](#4-redis-캐시-핵심-역할-요약)
5. [Redis 주요 캐시 키 및 만료 정책](#5-redis-주요-캐시-키-및-만료-정책)
6. [주요 API 엔드포인트](#6-주요-api-엔드포인트)
7. [외부 시스템 연동](#7-외부-시스템-연동)

---

## 1. 모듈 개요

`app` 모듈은 기업(B2B) 사용자 간의 원활한 마케팅 협업을 지원하기 위해 다음과 같은 핵심 도메인 기능을 제공합니다.

- **계정 및 권한 관리 (Core)**: 사용자(`User`), 파트너/주관사 조직(`Organization`), 프로필(`UserProfile`) 관리.
- **캠페인 라이프사이클 (Campaign)**: 캠페인의 생성·수정·삭제·검색 및 상태 변경(제안/기획/진행/완료/취소) 관리.
- **콘텐츠 승인 흐름 (Content/Report)**: AI 검수 연동, 담당자 승인/반려, 최종 리포트 생성.
- **마스터 데이터 (Master)**: 업종, 채널, 매체 등 서비스 전반에서 참조하는 기준 데이터 제공.
- **알림 (Notification)**: 실시간 이벤트 알림 발송 및 이력 조회.
- **파일 스토리지 (File)**: AWS S3 기반 파일 업로드/다운로드 관리.

---

## 2. 기술 스택

| 구분 | 기술 | 비고 |
|---|---|---|
| Language | Java 17 | |
| Framework | Spring Boot 3.x | |
| ORM | Spring Data JPA (Hibernate) | |
| Database | MariaDB | |
| Cache/Broker | **Valkey(Redis) Sentinel** | 캐시, 분산 락, Pub/Sub |
| Message Queue | Apache Kafka | AI 검수, 매칭 평가 연동 |
| Storage | AWS S3 | |
| API Doc | SpringDoc OpenAPI (Swagger) | |
| Service Discovery | Netflix Eureka Client | |

---

## 3. 도메인 모델 (ERD 개요)

핵심 도메인 간의 관계를 간략히 설명합니다.

- `User` ↔ `Organization`: 사용자는 하나의 조직에 속합니다.
- `Campaign` ↔ `Organization`: 캠페인은 특정 조직에 의해 생성됩니다.
- `Content` ↔ `Campaign`: 콘텐츠는 특정 캠페인의 산출물로 등록됩니다.
- `Content` ↔ `Report`: 최종 승인된 콘텐츠는 리포트를 생성합니다.
- `Notification` ↔ `User`: 알림은 특정 사용자에게 발송됩니다.

```mermaid
erDiagram
    Organization ||--o{ User : "소속"
    Organization ||--o{ Campaign : "생성"
    Campaign ||--o{ Content : "포함"
    Campaign ||--o{ CampaignMember : "참여"
    User ||--o{ CampaignMember : "참여"
    Content ||--o| Report : "생성"
    User ||--o{ Notification : "수신"

    Organization {
        Long idx PK
        String name
        String orgType "PARTNER | PRINCIPAL"
    }
    User {
        Long idx PK
        String userId
        String role "ADMIN | MANAGER | ..."
        Long organizationIdx FK
    }
    Campaign {
        Long idx PK
        String title
        String status "PROPOSAL | IN_PROGRESS | DONE"
        Long organizationIdx FK
    }
    Content {
        Long idx PK
        String aiJudgeResult
        String approvalStatus
        Long campaignIdx FK
    }
```

---

## 4. Redis 캐시 핵심 역할 요약

> `app` 모듈은 Valkey(Redis) Sentinel을 **단독**으로 사용하며, 타 MSA 모듈은 메인 백엔드를 통해서만 연동됩니다.

Redis는 서비스의 안정성과 성능을 극대화하기 위해 다음과 같이 **4가지 핵심 역할**을 수행합니다.

1. **🔐 인증/세션 관리**: 로그인 시 `Refresh Token`을 관리하며, API 요청마다 계정 및 권한을 검증하는 `UserAuthCache`를 제공합니다.
2. **📊 스프링 캐시 (Spring Cache)**: 부하가 높은 대시보드 데이터 및 캠페인, 태스크 목록을 캐싱하여 데이터베이스 부하를 최소화합니다.
3. **🔒 분산 락 (Distributed Lock)**: 중복 호출 및 멀티 Pod 간의 배치 스케줄러 중복 실행을 제어합니다.
4. **📡 Pub/Sub**: 다중 서버(Multi-Pod) 환경에서 실시간 SSE 알림을 브로드캐스팅합니다.

- **압축 직렬화**: JSON 캐시 데이터를 `GzipRedisSerializer`로 2차 압축하여 **약 70%의 메모리 공간 및 대역폭을 절감**합니다.
- **Sentinel 읽기/쓰기 분리**: Master 노드(쓰기/락/PubSub)와 Replica 노드(읽기 전용 캐시)로 요청을 분리하여 부하를 분산합니다.

---

## 5. Redis 주요 캐시 키 및 만료 정책

주요 캐싱 도메인의 라이프사이클에 맞춰 최적의 만료 정책(TTL)을 차등 설계하였습니다.

- **인증 토큰 / 세션**: `refresh:user:{userId}` (14일), `user:auth::{userIdx}` (60초)
- **실시간성 캐시**: 최근 활동 피드 (30초), 대시보드 통합 페이지 (2분), 캠페인 목록 (2분)
- **비즈니스 캐시**: 대시보드 요약 (3분), 분기 목표 (5분), 전년 대비 매출 (10분)
- **정적성 캐시**: KPI 템플릿 (1시간), 알림 설정 (30분)

```mermaid
gantt
    title 대표 TTL 정책 요약
    dateFormat X
    axisFormat %s초

    최근 활동 피드 (30s) : 0, 30
    인증 유저 캐시 (60s) : 0, 60
    대시보드 통합 (2m) : 0, 120
    대시보드 요약 (3m) : 0, 180
    분기 목표 / KPI카테고리 (5m) : 0, 300
```

> 💡 **상세 설정 파일, Lua 스크립트 코드, 캐시 테이블 상세 명세**는 바탕화면의 [redis.md](file:///C:/Users/Playdata/Desktop/redis.md) 파일에 자세히 명세되어 있습니다.

---

## 6. 주요 API 엔드포인트

| 기능 그룹 | 대표 엔드포인트 | 설명 |
|---|---|---|
| 계정 관리 | `POST /auth/login` | 로그인, JWT 발급 |
| 토큰 재발급 | `POST /auth/reissue` | Refresh Token → Access Token 재발급 |
| 로그아웃 | `POST /auth/logout` | Refresh Token 폐기 |
| 캠페인 | `GET /campaigns` | 캠페인 목록 조회 |
| 콘텐츠 | `POST /contents/{id}/approve` | 콘텐츠 승인 |
| 알림 | `GET /notifications` | 내 알림 목록 조회 |
| 알림 (SSE) | `GET /notifications/subscribe` | 실시간 알림 SSE 스트림 |
| 마스터 데이터 | `GET /industries` | 업종 목록 조회 |
| 대시보드 | `GET /dashboard` | 통합 대시보드 응답 |

---

| 시스템 | 연동 방식 | 목적 |
|---|---|---|
| **Spring Gateway** | HTTP / Spring Cloud Gateway | 클라이언트(프론트엔드) 진입점. JWT 인증 필터 적용 및 Eureka 기반 라우팅 제어 |
| **Netflix Eureka** | Eureka Client (Service Registry) | 각 분산 마이크로서비스 인스턴스의 IP/Port 정보 동적 등록 및 디스커버리 서비스 제공 |
| **AI Judge** | **Kafka 이벤팅** (`ai-judge.requests` / `completed`) | 광고 소재 검수 비동기 요청 및 검수 완료 이벤트 수신 (비동기 협업) |
| **Matching Evaluation** | **HTTP REST API** (`RestClient` 동기 연동) | 파트너사 매칭 평가 즉시 시작 요청, 진행 수집 및 최종 결과 조회 연동 (동기 협업) |
| **AWS S3** | AWS SDK (S3 Client) | 광고 검수 및 서비스 내 업로드 파일 스토리지 보관 및 스트리밍 다운로드 지원 |
| **MariaDB** | JDBC / Spring Data JPA | 사용자 권한, 캠페인, 태스크, 마스터 데이터의 영속성 비즈니스 데이터 저장 |
| **Valkey (Redis)** | Lettuce (Sentinel 연동) | 인증 세션, 대시보드 고속 조회 캐시, 스케줄러 분산 락, 실시간 SSE Pub/Sub 브로드캐스트 |

```mermaid
flowchart TD
    %% 중앙 핵심: app 모듈
    subgraph Core ["Core Monolith Backend"]
        APP["app (Core Monolithic Server)"]
    end

    %% Inbound 영역
    subgraph Inbound ["Inbound (요청 진입 및 이벤트 수신)"]
        GW["spring-gw (Spring Cloud Gateway) - Client HTTP API 라우팅"]
        KafkaListen["Kafka Consumer - ai-judge.completed 이벤트 완료 수신"]
        RedisSub["Redis Pub/Sub 리스너 - sse:events 실시간 알림 수신"]
    end

    %% Outbound RDB / Cache / Storage Infrastructure
    subgraph Infrastructure ["Infrastructure (데이터베이스 & 캐시 스토리지)"]
        DB["MariaDB RDB - 비즈니스 데이터 영속화"]
        VALKEY["Valkey Sentinel Redis - 캐시, 분산 락, SSE 채널"]
        S3["AWS S3 Storage - 원본 광고소재 파일 보관"]
    end

    %% Outbound 타 MSA 및 발견 서비스 연동
    subgraph ExternalServices ["Outbound Integrations (타 마이크로서비스 연동)"]
        ME["matching-evaluation - HTTP REST API / RestClient 동기식 호출"]
        KafkaPublish["Kafka Producer - ai-judge.requests 비동기 검수 요청 발행"]
        Eureka["Netflix Eureka Server - Eureka Client 서비스 등록"]
    end

    %% Inbound 연결 관계
    GW -->|HTTP API 전달| APP
    KafkaListen -->|검수 결과 반영| APP
    RedisSub -->|SSE 로컬 전송| APP

    %% Outbound 인프라 연결 관계
    APP -->|1. JPA / JDBC 데이터 저장| DB
    APP -->|2. 캐시 조회 & 분산 락 획득 & SSE 발행| VALKEY
    APP -->|3. S3 원본 파일 업로드/스트리밍| S3

    %% Outbound 타 시스템 연동 관계
    APP -->|4. HTTP REST 통신| ME
    APP -->|5. Kafka 이벤트 발행| KafkaPublish
    APP -.->|6. Eureka Client 등록| Eureka
```
