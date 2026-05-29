# 1. Campaign 도메인 (Campaign Domain)

## 1. 도메인 개요 (Domain Overview)
Campaign 도메인은 Callog 서비스의 최상위 비즈니스 단위이자 중심 도메인입니다. 마케팅 제휴 캠페인의 기획, 실행, 분석 및 파트너십 구축까지의 전체 생명주기(Lifecycle)를 관리합니다. 각 캠페인은 본사, 계열사 및 외부 파트너가 공동으로 협업하는 고유한 논리적 공간을 형성하며, 캠페인의 메타데이터(목표, 예산, 예상 수익, 타겟, 일정, 협력사 목록 등)와 성과 지표(KPI)를 종합적으로 제어합니다.

> **💡 연동 기술 스택**
> - **MariaDB (RDB)**: 캠페인의 기본 메타데이터 및 상태 정보, KPI 구조, 참여 인원 관계 등을 엄격한 스키마 기반으로 영속화합니다.
> - **Redis/Valkey**: 대시보드의 30초 스캔을 실시간으로 보장하기 위해 전사 캠페인의 요약 통계 지표(전체 진행률, 지연 업무 수 등)를 캐싱하고 관리합니다.

---

## 2. 권한 아키텍처 및 계층 구조 (Authorization Architecture)
Callog는 B2B 마케팅 플랫폼에 맞게 3대 운영자 계층에 따라 화면 내 컴포넌트의 데이터와 뷰를 동적으로 제어(Dynamic UI Rendering)합니다. 별도의 웹페이지 분기 없이, 하나의 대시보드 및 상세 화면 내에서 권한에 따라 렌더링 영역이 결정됩니다.

```mermaid
graph TD
    User([사용자 접속]) --> GetRole[사용자 조직 및 권한 조회]
    GetRole --> HQ[HQ Admin / 본사 운영자]
    GetRole --> PA[PA Admin / 협력사 매니저]
    GetRole --> Staff[Staff / 실무자]
    
    HQ -->|전체 조회/수정/승인 권한| RenderAll[전사 캠페인 모니터링 & KPI/정산 승인 & 내보내기 활성화]
    PA -->|소속 조직 권한| RenderOrg[소속 캠페인 수정 & 팀원 초대 & 파트너 제안/검수 요청 활성화]
    Staff -->|할당된 권한| RenderStaff[소속 캠페인 단순 조회 & 할당된 콘텐츠 작성 및 임시저장 활성화]
```

- **HQ Admin (본사 운영자 / `ROLE_ADMIN` & `HEADQUARTERS`)**
  - 전사 계열사 및 협력사가 생성한 모든 캠페인을 합산 모니터링 및 최종 의사결정을 수행합니다.
  - 캠페인 공개 범위(Visibility) 조정, 최종 정산 및 검수 승인, 전체 보고서 PDF/CSV 내보내기 권한을 가집니다.
- **PA Admin (협력사 관리자 / `ROLE_GENERAL_MANAGER` & `AFFILIATE/EXTERNAL`)**
  - 자기 조직이 생성했거나 초대받아 참여 중인 특정 캠페인의 세부 정보, 일정(마일스톤), 팀 멤버를 관리합니다.
  - 실무자가 올린 AI 검수 건에 대한 검토 및 본사 승인 요청 권한을 보유합니다.
- **Staff (실무자 / `ROLE_USER`)**
  - 자신에게 할당된 콘텐츠 카드 작성, 마감 기한 준수, 개별 자료 업로드 및 AI 검수 요청 등의 단위 작업을 수행합니다.

---

## 3. 사용자 시나리오 (User Scenarios)

### 시나리오 1: 본사/계열사 매니저의 캠페인 개설 및 협업 환경 조성
1. **캠페인 개설**: PM 조직 매니저(`PA Admin` 이상)가 새 캠페인을 생성하고 이름, 기간, 목적, 고유 색상을 지정합니다. (초기 상태: `draft`)
2. **파트너 및 팀원 초대**: 캠페인 상세의 '참여자 설정' 탭에서 사내 동료 및 외부 협력사 담당자를 검색하여 다중 초대합니다.
3. **캠페인 소개 게시**: 외부 제안을 받기 위해 소개글 및 제안 필수 조건(RFP)을 작성하고 공개 상태(`recruiting`)로 변경합니다.

```mermaid
sequenceDiagram
    actor Manager as PM 매니저 (PA Admin)
    participant UI as 프론트엔드
    participant Server as App 서비스 (Backend)
    participant DB as MariaDB (RDB)

    Manager->>UI: 캠페인 생성 버튼 클릭 및 정보 입력
    UI->>Server: POST /api/campaigns (생성 요청)
    Server->>DB: INSERT INTO campaigns (상태: draft)
    Server-->>UI: 생성 완료 및 publicId 반환
    UI-->>Manager: 캠페인 상세 오버뷰 화면 렌더링
    
    Manager->>UI: 참여자 설정 탭 이동 및 외부 협력사 초대
    UI->>Server: POST /api/campaigns/{id}/invitations
    Server->>DB: INSERT INTO campaign_invitations
    Server-->>UI: 초대 알림 발송 완료
```

---

## 4. 핵심 화면 및 기능 (Core Features)

### A. 캠페인 목록 및 대시보드 (`/dashboard`, `/campaigns`)
- **전사 요약 대시보드**: 본사 관리자가 30초 내에 전사 마케팅 흐름을 한눈에 파악할 수 있도록 전체 진행률, 검수 대기 항목, 지연 업무를 거대 KPI 숫자(40px+)로 렌더링합니다.
- **필터링 & 파이프라인**: 상태별(초안, 진행중, 모집중, 완료 등) 캠페인 목록 필터 및 간트/파이프라인 시각화를 제공합니다.

### B. 캠페인 상세 및 오버뷰 (`/campaigns/{campaignId}`)
- **탭 네비게이션**: 하나의 엔트리포인트에서 아래 6가지 컨텍스트를 신속하게 전환합니다.
  1. **캠페인 오버뷰**: 기간, 완료율, ESG 점수 패널, 실시간 KPI 성과 요약.
  2. **팀 보드 보기**: 칸반 형태의 업무 흐름 관리.
  3. **자료 검수**: AI 검수 및 본사 최종 승인 관리.
  4. **참여자 설정**: 파트너사 협업 관계도 관리.
  5. **캠페인 성과/KPI**: 본사 조직 목표와 연계된 KPI 달성 추이 분석. (외부 파트너 숨김 처리)
  6. **매칭 탭**: 파트너가 제출한 제안서 검토 및 5축 적합도 평가 연동.

### C. 캠페인 소개 및 파트너 제안 (`/campaigns/{campaignId}/intro`)
- 외부 협력사가 열람할 수 있는 RFP 규격 소개 페이지로, 마감일 디데이(D-Day) 카운트다운을 제공하고 제안서를 제출할 수 있는 통로가 됩니다.

---

## 5. 상태 및 엣지 케이스 (States & Edge Cases)

### 캠페인 라이프사이클 상태 기계
```mermaid
stateDiagram-v2
    [*] --> draft : 캠페인 신규 생성
    draft --> recruiting : RFP 공고 및 파트너 모집 시작
    recruiting --> reviewing : 제안서 접수 및 매칭 평가 진행
    reviewing --> active : 최종 협력사 매칭 및 실행 돌입
    active --> completed : 모든 업무 및 검수 완료
    completed --> closed : 성과 분석 후 최종 종료 (Read-Only)
    active --> closed : 중도 폐기 및 종료
```

### 주요 예외 처리 및 엣지 케이스
- **Closed(종료) 캠페인의 불변성**: 캠페인 상태가 `closed`로 변경되면 백엔드 API 수준에서 수정(PUT/PATCH) 요청에 대해 `400 Bad Request` 에러를 반환하고, 프론트엔드는 모든 입력 폼과 승인/편집 버튼을 비활성화(`disabled`) 혹은 숨김 처리합니다.
- **KPI 미입력 예외**: 캠페인의 KPI 실측값이 채워지지 않았을 경우, `0%`가 아닌 `-`로 화면에 표시하여 의도적인 무실적 상태와 데이터 누락을 시각적으로 명확히 분별하도록 예외 처리합니다.
- **초대 수락 충돌 방지**: 이미 캠페인에 가입된 조직이나 중복된 계정을 초대하려 할 때, `CampaignMember` 유니크 키 제약을 통해 사전 차단하고 사용자에게 경고 메시지를 노출합니다.

---

## 6. 주요 사용자 인터랙션 (Key Interactions)
- **Premium Glassmorphism**: 보라-인디고-핑크 그라데이션 배경(`linear-gradient(135deg, #e0e7ff 0%, #f3e8ff 50%, #fae8ff 100%)`) 위에 `backdrop-filter: blur(24px)` 처리된 고휘도 반투명 카드를 얹어 B2B 최고급 솔루션 느낌의 시각적 즐거움을 줍니다.
- **아치 게이지 & 곡선 시각화**: 막대그래프 대신 둥근 마감 처리가 적용된 원형 및 아치형 게이지를 활용하여 목표 달성률과 기간 경과 수준을 즉각 스캔하도록 설계했습니다.
- **Canary/Blue-Green 배포 스위칭**: 배포 단계에서 무중단 롤오버를 적용하여 사용자가 캠페인을 등록하고 있을 때 연결이 끊기지 않는 매끄러운 세션 전환 경험을 보장합니다.

---

## 7. 타 도메인과의 관계 (Domain Interdependence)

```mermaid
graph LR
    Campaign[Campaign 도메인] -->|포함 관계 / 일정 동기화| TeamBoard[Team Board 도메인]
    Campaign -->|평가 대상 매핑| Matching[Matching Evaluation 도메인]
    Campaign -->|검수 가이드라인 제공| Frame[Campaign Frame 도메인]
    Campaign -->|이벤트 발생 시 송신| Notification[Notification 도메인]
```

- **Team Board 도메인**: 캠페인의 일정(시작일/종료일)이 변경되면, 하위 마일스톤 및 업무(`Task`)들의 마감 기한이 캠페인 범위를 벗어나지 않도록 검증기가 트리거됩니다.
- **Matching Evaluation 도메인**: 캠페인의 목표 지표와 협력사의 혜택을 매칭 평가하기 위한 연결 키 역할을 수행합니다.
- **Campaign Frame 도메인**: 캠페인이 설정한 마케팅 채널 유형(SNS, 포스터 등)에 대응하는 표준 템플릿 프레임을 제공받아 에디터와 연동시킵니다.
- **Notification 도메인**: 캠페인 상태 변경, 신규 파트너 수락, 협업 초대 시 SSE(Server-Sent Events)를 통해 실시간 알림을 발송합니다.
