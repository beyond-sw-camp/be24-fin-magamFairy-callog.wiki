<html><body>
<!--StartFragment--><h1 data-pm-slice="1 4 []">📦 App 모듈 (Monolithic Core) 시스템 명세서</h1><p><strong><code>app</code></strong> 모듈은 캘로그(Callog) 서비스의 중심이 되는 메인 백엔드 애플리케이션입니다. 마이크로서비스(MSA)로 분리된 AI 검수(<code>aijudge</code>)와 매칭 평가(<code>matching-evaluation</code>)를 제외한 플랫폼의 모든 핵심 비즈니스 로직과 기준(Master) 데이터 관리를 담당합니다.</p><h2>1. 도메인 개요 (Domain Overview)</h2><p><code>app</code> 모듈은 기업(B2B) 사용자 간의 원활한 마케팅 협업을 지원하기 위해 다음과 같은 핵심 도메인 기능을 제공합니다.</p><ul><li><p><strong>계정 및 권한 관리 (Core)</strong>: 사용자(<code>User</code>), 파트너/주관사 조직(<code>Organization</code>), 프로필(<code>UserProfile</code>) 관리.</p></li><li><p><strong>캠페인 라이프사이클 (Campaign)</strong>: 캠페인 생성부터 RFP 관리(<code>CampaignIntro</code>), 파트너 초대(<code>CampaignInvitation</code>), KPI 트래킹(<code>CampaignKpi</code>), 피드 로깅(<code>CampaignActivity</code>)까지의 전 과정 관리.</p></li><li><p><strong>협업 팀 보드 (Team Board)</strong>: 마일스톤(<code>MileStones</code>) ➔ 업무 파트(<code>TaskParts</code>) ➔ 세부 티켓(<code>Task</code>)으로 이어지는 계층형 WBS 및 칸반/간트 보드 지원.</p></li><li><p><strong>마케팅 혜택 및 조건 협의 (Matching)</strong>: 파트너사에서 제공하는 혜택(<code>PartnerBenefits</code>)의 재고, 단가, 운영 조건 규정.</p></li><li><p><strong>AI 판사 오케스트레이션 (Ad Check)</strong>: AI 검수 작업(<code>AdCheckJob</code>)의 상태(State)를 추적하고, 최종 리뷰 승인/반려(<code>AdReviewRequest</code>) 워크플로우를 담당.</p></li></ul><h2>2. 시스템 아키텍처 및 데이터 흐름 (Data Flow)</h2><p><code>app</code> 모듈은 RDB 트랜잭션을 책임지며, 무거운 분석 작업은 외부 모듈로 위임(Delegation)하는 아키텍처를 가집니다.</p><h3>🔄 데이터 흐름도</h3><ol><li><p><strong>Client Request</strong>: 웹/앱 클라이언트가 <code>app</code> 모듈의 REST API 호출.</p></li><li><p><strong>Master Data Transaction</strong>: <code>app</code> 모듈은 MySQL(RDB)에 즉각적인 상태(Status)와 메타데이터를 ACID 트랜잭션으로 저장.</p></li><li><p><strong>Event Publishing (Kafka)</strong>:</p><ul><li><p><em>AI 검수 요청 시:</em> <code>AdCheckJob</code>을 <code>QUEUED</code> 상태로 RDB에 저장 후, Kafka로 검수 요청 이벤트 발행.</p></li><li><p><em>매칭 평가 요청 시:</em> <code>Campaign</code>과 <code>Benefit</code>의 의존성을 끊은 DTO(<code>StartEvaluation</code>)를 생성하여 메시지 큐로 전달.</p></li></ul></li><li><p><strong>Async Callback &amp; Polling</strong>:</p><ul><li><p><code>aijudge</code> 모듈이 분석을 마치면 <code>app</code> 모듈로 완료 이벤트를 전달.</p></li><li><p><code>app</code> 모듈은 <code>AdCheckJob.markSucceeded()</code> 등의 도메인 메서드를 호출하여 RDB 상태를 <code>SUCCEEDED</code>로 갱신하고, NoSQL에 저장된 상세 데이터의 식별자(<code>mongoDocumentId</code>)를 연결함.</p></li></ul></li></ol><h2>3. 핵심 데이터 모델 설계 (Data Modeling)</h2><p>객체 지향적인 도메인 모델 패턴을 적극 활용하여 Entity 내부에 비즈니스 로직을 응집시켰습니다.</p><h3>🔑 주요 엔티티 설계 포인트</h3><ul><li><p><strong><code>Campaign</code> 중심의 별포진(Star) 스키마</strong>:</p><ul><li><p>캠페인을 중심으로 <code>CampaignParticipant</code>, <code>CampaignMember</code>, <code>Task</code>, <code>CampaignIntro</code> 등이 연관 관계(<code>@ManyToOne</code>, <code>@OneToMany</code>)를 맺고 있습니다.</p></li><li><p>조회 성능을 위해 <code>tags</code>, <code>partners</code>, <code>campaignMethods</code> 등의 단순 목록은 <code>@ElementCollection</code>과 <code>@CollectionTable</code>을 활용해 관리합니다.</p></li></ul></li><li><p><strong>팀 보드 (Team Board) 1급화 지원</strong>:</p><ul><li><p><code>Task</code> 엔티티는 <code>TaskParts</code>나 <code>MileStones</code>에 속할 수도 있지만, 개인 업무의 경우 캠페인에 직접 매핑(<code>campaign_id</code>)될 수 있도록 유연하게 설계되었습니다.</p></li></ul></li><li><p><strong>Auditing 및 이력 관리</strong>:</p><ul><li><p><code>@CreatedDate</code>, <code>@LastModifiedDate</code> 등을 활용하여 <code>Task</code>, <code>MileStones</code> 등의 변경 이력을 자동 추적합니다.</p></li></ul></li><li><p><strong>Enum을 통한 엄격한 상태 관리</strong>:</p><ul><li><p>상태값(<code>TaskStatus</code>, <code>AdCheckJobStatus</code>, <code>KpiCategory</code> 등)은 모두 Enum으로 관리되어 타입 안정성을 보장합니다.</p></li></ul></li></ul><h2>4. 시스템 인프라 및 배포 아키텍처 (Infrastructure Architecture)</h2><ul><li><p><strong>Application Framework</strong>: Spring Boot (Java 17+)</p></li><li><p><strong>ORM / Data Access</strong>: Spring Data JPA, Hibernate</p></li><li><p><strong>Primary Database</strong>: MySQL (무결성이 중요한 트랜잭션 데이터 보관)</p></li><li><p><strong>Secondary Database 연동</strong>: MongoDB (RDB Entity 내에 <code>mongoDocumentId</code>를 보관하여, 클라이언트 요청 시 Mongo에서 대용량 비정형 JSON Payload를 병합하여 반환)</p></li><li><p><strong>Message Broker</strong>: Apache Kafka (MSA 간 비동기 통신)</p></li><li><p><strong>Object Storage</strong>: AWS S3 호환 스토리지 (프로필 이미지 <code>profileImageKey</code>, AI 검수 파일 <code>fileObjectKey</code> 등 바이너리 데이터 보관)</p></li></ul><h2>5. 핵심 기술적 차별점 및 비즈니스 로직 분석</h2><p><code>app</code> 모듈의 코드베이스에서 돋보이는 기술적, 비즈니스적 차별점입니다.</p><h3>🛡️ 도메인 주도 설계(DDD) 기반의 상태(State) 캡슐화</h3><p><code>AdCheckJob</code>과 같은 엔티티는 상태 변경 시 단순 Setter를 사용하지 않습니다.</p><pre><code>// 외부에서 함부로 상태를 바꾸지 못하고 비즈니스 규칙에 따라 처리됨
public void markFailed(String errorMessage, String resultPayload, String mongoDocumentId, ...) {
    this.status = AdCheckJobStatus.FAILED;
    this.currentStep = AdCheckJobStep.FAILED;
    this.errorMessage = errorMessage;
    this.mongoDocumentId = mongoDocumentId;
    this.finishedAt = LocalDateTime.now();
    clearFileBytes(); // 메모리 및 DB 용량 확보를 위해 바이너리 해제
}
</code></pre><h3>💡 의존성 분리 (Decoupling) 및 DTO 매핑</h3><p>타 모듈(<code>matching-evaluation</code>)로 메시지를 보낼 때, JPA 엔티티를 직접 넘기지 않고 <code>BenefitRes</code>, <code>CampaignRes</code> 등 스펙이 고정된 정적 DTO 구조체로 변환하여 Kafka로 발행합니다. 이는 모듈 간의 결합도를 획기적으로 낮춥니다.</p><h3>⚡ Polyglot Persistence의 우아한 통합</h3><p>RDB와 NoSQL의 장점을 모두 취합니다. <code>AdCheckJob</code>에는 진행률(<code>progressPercent</code>), 상태(<code>status</code>) 등 검색과 트랜잭션이 필요한 컬럼만 RDB에 두고, 수천 줄에 달할 수 있는 AI 분석 상세 결과는 <code>resultPayload</code>나 <code>mongoDocumentId</code>로 분리하여 RDB의 부하를 최소화했습니다.</p><h2>6. 엔드포인트 명세 (API Specification)</h2><p>주요 도메인을 기준으로 RESTful 원칙에 따라 설계된 API 엔드포인트 구조입니다. (상세 필드는 Swagger UI 참조)</p>
<html><body>

| 도메인 | HTTP Method | Endpoint URI | 설명 |
| -- | -- | -- | -- |
| Campaign | POST | /api/v1/campaigns | 신규 캠페인 마스터 생성 |
  | PUT | /api/v1/campaigns/{id}/intro | 캠페인 상세 소개(RFP) JSON 정보 업데이트 | 
  | POST | /api/v1/campaigns/{id}/invitations | 파트너 조직 캠페인 초대 발송 |
| Team Board | POST | /api/v1/campaigns/{id}/milestones | 마일스톤 생성 |
  | POST | /api/v1/tasks | 단일 티켓(Task) 생성 및 담당자 할당 |
  | PATCH | /api/v1/tasks/{taskId}/status | 티켓 진행 상태 변경 (TODO -> IN_PROGRESS) |
| Ad Check | POST | /api/v1/ad-checks | 마케팅 에셋 파일 업로드 및 AI 검수 비동기 요청 |
  | GET | /api/v1/ad-checks/{jobId} | 검수 진행률(Progress) 및 요약 상태 조회 |
  | POST | /api/v1/ad-checks/reviews/{id}/approve | AI 판정 후 인간 담당자의 최종 사용 승인 |
| Matching | POST | /api/v1/benefits | 파트너 제공 가능 혜택 및 조건 등록 |
  | POST | /api/v1/evaluations/start | 혜택-캠페인 간 타당성 AI 평가 트리거 (Kafka 발행) |

<!--EndFragment-->
</body>
</html>

<!--EndFragment-->
</body>
</html>