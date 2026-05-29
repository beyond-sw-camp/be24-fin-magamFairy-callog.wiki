# 2. Team Board 도메인 (Team Board Domain)

## 1. 도메인 개요 (Domain Overview)
Team Board 도메인은 마케팅 캠페인의 실행 단계에서 발생하는 구체적인 마일스톤(일정 기준선), 업무 파트(역할 영역), 그리고 개별 업무 단위(`Task`)를 효율적으로 조율하고 제어하는 협업의 핵심 공간입니다. 사용자는 칸반(Kanban) 보드와 통합 캘린더 화면을 통해 다수의 파트너가 공동 작업하는 대형 업무 프로세스를 한눈에 파악하고 흐름을 제어할 수 있습니다.

> **💡 연동 기술 스택**
> - **MariaDB (RDB)**: `milestones`, `task_parts`, `tasks` 테이블 간의 1:N 트랜잭션 관계를 맺고 상태 및 기한 데이터를 관리합니다.
> - **Valkey/Redis**: 동시 드래그앤드롭 변경 작업 시 동시성 이슈를 예방하기 위한 분산 락(Distributed Lock)과 실시간 칸반 상태 동기화 캐시로 동작합니다.

---

## 2. 권한 아키텍처 및 계층 구조 (Authorization Architecture)
팀 보드는 모든 사용자가 실시간으로 협업하는 접점이므로, 각 계층 권한에 따라 조작할 수 있는 범위가 엄격하게 가드됩니다.

```mermaid
graph TD
    User([팀 보드 접속]) --> CheckAuth[역할 및 소속 파악]
    CheckAuth --> HQ[HQ Admin / 본사 운영자]
    CheckAuth --> PA[PA Admin / 협력사 매니저]
    CheckAuth --> Staff[Staff / 실무자]
    
    HQ -->|글로벌 모니터링| ReadAllTasks[전사 칸반 보드 통합 조회 & 본사 승인 대기 결재 승인/반려]
    PA -->|캠페인 소유권| WriteMilestone[마일스톤/업무 파트 개설 & 신규 Task 생성 및 담당자 배정]
    Staff -->|태스크 실무| MoveTask[본인 배정 Task의 상태 전환 backlog -> in_progress -> review_requested]
```

- **HQ Admin (본사 운영자)**
  - 전사 계열사/대행사들의 칸반을 통합 검색하고 모니터링합니다.
  - '본사 승인 대기(`hq_pending`)' 상태로 진입한 최종 산출물 태스크를 승인(`completed`)하거나 반려(`revising`)하여 수정을 유도합니다.
- **PA Admin (협력사 관리자 / PM)**
  - 업무 파트(`TaskParts`)를 생성하여 조직별 역할 범위를 구분하고, 마일스톤(`MileStones`)을 생성하여 주요 일정 이정표를 꼽습니다.
  - 신규 `Task` 카드를 생성하고, 담당자 지정 및 우선순위(HIGH/MEDIUM/LOW)를 설정할 수 있습니다.
- **Staff (실무자)**
  - 배정된 태스크 카드 안에서 에디터를 열고 작업을 진행합니다.
  - 자신의 작업 진척도에 따라 카드를 `backlog` -> `in_progress` -> `review_requested`(검수 요청) 상태로 직접 전환할 수 있습니다.

---

## 3. 사용자 시나리오 (User Scenarios)

### 시나리오 1: 마케팅 업무 할당 및 검수 라이프사이클 흐름
1. **업무 개설 및 배정**: PM 조직 매니저(`PA Admin`)가 "SNS 인스타그램 홍보 배너 작성"이라는 **Task**를 생성하고, 실무자(`Staff`)를 담당자로 배정하며 마일스톤과 마감일을 지정합니다. (상태: `backlog`)
2. **작업 착수**: 배정받은 실무자가 작업을 개시하며 태스크를 `in_progress`로 이동시킵니다.
3. **자료 업로드 및 검수 요청**: 실무자가 콘텐츠 에디터에서 에셋 및 본문 작성을 완료한 후, 이를 '검수 요청'으로 전환하여 AI 검수 엔진에 넘깁니다. (상태: `review_requested`)
4. **본사 결재 대기**: AI 검수 합격 후, 본사의 결재가 필요한 산출물은 자동으로 본사 운영자에게 인계됩니다. (상태: `hq_pending`)
5. **완료**: 본사 매니저가 승인하면 상태가 `completed`로 확정됩니다.

---

## 4. 핵심 화면 및 기능 (Core Features)

### A. 캠페인 상세 내 팀 보드 뷰 (`/campaigns/{campaignId}` 탭 2)
- **6단 칸반 파이프라인**: 
  - `백로그` (할당 대기 및 준비) ➔ `진행 중` (실무 진행) ➔ `검수 요청` (AI 자율 검수 진행 중) ➔ `본사 승인 대기` (본사 운영자 최종 검수 대기) ➔ `수정 중` (반려 후 보완 단계) ➔ `완료` (승인 완료)
- **마일스톤/업무 파트 생성 모달**: 일정의 마스터 뼈대가 되는 마일스톤과 부서/파트 단위의 태스크 그룹을 빠르게 직관적으로 선언합니다.

```mermaid
graph LR
    Backlog[백로그] --> InProgress[진행 중]
    InProgress --> ReviewReq[검수 요청]
    ReviewReq --> HQPending[본사 승인 대기]
    ReviewReq --> Revising[수정 중]
    HQPending --> Completed[완료]
    HQPending --> Revising[수정 중]
    Revising --> InProgress
```

### B. 통합 팀 보드 대시보드 (`/team-board`)
- **글로벌 칸반 스캔**: 모든 캠페인과 조직을 아우르는 전체 태스크를 정밀 분석합니다.
- **다차원 필터링**: 담당자(아바타 검색), 우선순위(HIGH/MEDIUM/LOW), 마감 임박 순서로 조건부 필터링 및 검색이 동작합니다.

### C. 캘린더 연동 뷰 (`/calendar`)
- 일정이 지정된 모든 마일스톤과 업무의 마감일이 캘린더 상에 다이나믹 캘린더 이벤트로 매핑되어, 드래그앤드롭으로 일정을 유연하게 조율할 수 있습니다.

---

## 5. 상태 및 엣지 케이스 (States & Edge Cases)

### 상태 변화 규칙 및 게이트웨이 검증
```mermaid
stateDiagram-v2
    backlog --> in_progress : 작업 착수 (Staff)
    in_progress --> review_requested : AI 검수 요청 (Staff/PA Admin)
    review_requested --> hq_pending : AI 검수 통과 & 본사 최종 승인 요구 시
    review_requested --> revising : AI 검수 기각 / 규격 에러
    hq_pending --> completed : 본사 최종 승인 (HQ Admin)
    hq_pending --> revising : 본사 최종 반려 (HQ Admin)
    revising --> in_progress : 재수정 진행
```

### 주요 예외 처리 및 엣지 케이스
- **일정 범위 오버플로우 차단 (Date Validation)**: 하위 태스크의 마감 기한(`endDate`)은 소속된 마일스톤(`MileStones`) 또는 캠페인의 일정을 벗어날 수 없습니다. 만약 상위 일정을 벗어나는 수동 지정이 발생하면 백엔드 도메인 유효성 검사기에서 예외가 발생하여 `422 Unprocessable Entity` 에러를 반환합니다.
- **본사 승인 강제 우회 방지**: 실무자나 파트너 매니저가 드래그앤드롭 UI 또는 API 조작을 통해 `hq_pending` 상태를 생략하고 곧바로 `completed` 상태로 전환을 유도할 시, 세션 권한 필터가 작동하여 `Access Denied` 예외를 발생시키고 해당 조작을 원복시킵니다.
- **우선순위 필(Priority Pill) 표기**: 태스크에 지정된 우선순위(`TaskPriority`)에 따라 카드의 시각 피드백 디자인이 다이나믹하게 변경됩니다.

---

## 6. 주요 사용자 인터랙션 (Key Interactions)
- **Smooth Drag & Drop**: HTML5 Drag & Drop API와 로컬 상태(Store) 동기화를 결합하여 카드를 옮길 때 끊김이 없으며, 서버 저장 실패 시 원래 상태로 자연스럽게 되돌아오는 Fallback 트랜지션 애니메이션이 설계되어 있습니다.
- **Avatar Stack & Human Clues**: 카드 내부에는 담당 실무자들의 프로필 아바타 스택이 렌더링되며, 호버 시 상세 정보 툴팁이 슬라이드 오픈됩니다.

---

## 7. 타 도메인과의 관계 (Domain Interdependence)
- **Campaign 도메인**: 팀 보드의 Task 완료율 및 지연 태스크 개수가 캠페인 상세 오버뷰 화면의 도넛 및 아치형 게이지 메트릭에 즉각 실시간 연산 반영됩니다.
- **AI Judge 도메인**: 태스크 상태가 `review_requested`로 전환되면, 해당 태스크에 업로드된 에셋들이 AI Judge 모듈로 전송되어 OpenAI GPT-4 가이드라인 검수 분석 파이프라인이 즉시 기동됩니다.
- **Notification 도메인**: 자신에게 신규 업무가 배정되었거나, 마감 기한이 임박(24시간 전)했거나, 본인의 요청이 본사 매니저에 의해 반려되었을 때 SSE(Server-Sent Events) 이벤트 채널을 타고 즉시 모니터 헤더로 실시간 브로드캐스팅 알림이 발송됩니다.
- **Reference 도메인**: 에디터 컴포넌트 내부에서 자료 작성 시, Reference 도메인의 풍부한 홍보 소재 카달로그를 검색하여 다이렉트로 태스크 본문에 임베딩할 수 있습니다.
