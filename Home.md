# Callog 개발 위키

Callog는 기업 간(B2B) 캠페인 기획, 파트너 매칭, 팀 협업, KPI 관리, AI 기반 광고 검수를 지원하는 통합 마케팅 협업 플랫폼입니다.

이 위키는 Callog 프로젝트의 기능 구조, 백엔드 모듈, 데이터 모델, 운영 문서를 찾기 위한 최상위 진입점입니다. 상세한 시스템 아키텍처와 배포 구조는 별도 문서에서 다룹니다.

## 1. 프로젝트 개요

Callog는 캠페인 기획부터 실행, 파트너 매칭, 업무 관리, 광고 검수까지 하나의 흐름으로 관리할 수 있도록 설계되었습니다.

주요 기능은 다음과 같습니다.

| 구분 | 설명 |
| --- | --- |
| 캠페인 관리 | 캠페인 생성, 참여자 관리, 활동 이력, KPI 관리 |
| 파트너 매칭 | 캠페인 목표와 파트너 혜택을 기반으로 적합성 평가 |
| 팀 협업 | 캠페인별 업무, 일정, 마감 관리 |
| 광고 검수 | OCR/Layout/AI 분석을 통한 광고 소재 검수 |
| 알림 | 업무 변경, 검수 완료, 캠페인 변경 사항 실시간 전달 |

## 2. 도메인 개요

Callog의 주요 도메인은 다음과 같습니다.

| 도메인 | 설명 | 상세 문서 |
| --- | --- | --- |
| Core | 사용자, 인증, 조직 정보를 관리하는 기반 도메인 | [[1. Core 도메인]] |
| Campaign | 캠페인 기본 정보, 참여자, 초대, 활동 이력을 관리 | [[2. Campaign 도메인]] |
| Team Board | 캠페인 실행을 위한 업무와 일정을 관리 | [[3. Team Board 도메인]] |
| Campaign Frame | 캠페인 기획에 활용하는 템플릿을 관리 | [[4. Campaign Frame 도메인]] |
| Matching & Evaluation | 캠페인과 파트너 혜택의 적합성을 평가 | [[5. Matching Evaluation 도메인]] |
| AI Judge | 광고 소재의 법적/브랜드 리스크를 검수 | [[6. AI Judge 도메인]] |
| Notification | 알림 이력 저장과 실시간 알림 전달을 담당 | [[7. Notification 도메인]] |
| Reference | 마케팅 산출물 제작에 활용할 레퍼런스를 관리 | [[8. Reference 도메인]] |

## 3. 백엔드 모듈

코드베이스는 다음 모듈로 구성됩니다.

| 모듈 | 설명 | 상세 문서 |
| --- | --- | --- |
| `app` | 핵심 비즈니스 API 서버 | [[app (monolith) 모듈]] |
| `aijudge` | 광고 검수 전담 모듈 | [[AI‐Judge 모듈]] |
| `matching-evaluation` | 매칭 평가 전담 모듈 | [[matching‐evaluation 모듈]] |

## 4. 데이터 문서

- [RDB(MariaDB) ERD](https://beyond-sw-camp.github.io/be24-fin-magamFairy-callog/table_definition.html)
- [RDB(MariaDB) 테이블 명세서](https://beyond-sw-camp.github.io/be24-fin-magamFairy-callog/erd.html)
- [NoSQL(MongoDB) 컬렉션 명세서](https://beyond-sw-camp.github.io/be24-fin-magamFairy-callog/mongodb_definition.html)
- [Redis 캐시 설계서](https://raw.githack.com/beyond-sw-camp/be24-fin-magamFairy-callog/main/docs/redis_spec.png)
- [Redis 캐시 명세서](https://raw.githack.com/beyond-sw-camp/be24-fin-magamFairy-callog/main/docs/redis_definition.html)

## 5. 주요 문서 바로가기

### 설계 문서

- [[시스템 아키텍처]]
- [[Kafka 이벤트 설계]]
- [[Redis 활용 전략]]
- [[S3 파일 저장 전략]]
- [[SSE 알림 설계]]

### 개발 및 운영 문서

- [[API 명세]](https://raw.githack.com/beyond-sw-camp/be24-fin-magamFairy-callog/main/docs/API%20%EB%AA%85%EC%84%B8%EC%84%9C.html)
- [[테스트 가이드]]
- [[배포 가이드]]
- [[CI-CD]]
- [[장애 대응 및 모니터링]]
