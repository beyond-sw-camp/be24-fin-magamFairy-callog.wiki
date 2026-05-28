<html><body>
<!--StartFragment--><h1 data-pm-slice="0 0 []">🚀 Callog 서비스 개발 위키</h1><p>환영합니다! 이 문서는 <strong>Callog(캘로그)</strong> 프로젝트의 백엔드 시스템 아키텍처 및 도메인 데이터 모델을 파악하기 위한 최상위 진입점(Index)입니다.</p><p>Callog는 기업 간(B2B) 캠페인 기획, 파트너 매칭, 팀 협업(보드), 그리고 AI 기반의 광고 검수까지 지원하는 통합 마케팅 협업 플랫폼입니다.</p><h2>🏗️ 1. 시스템 아키텍처 및 데이터베이스 전략</h2><p>Callog는 모놀리식(Monolithic) 앱 서버를 중심으로, 특정 특화 기능(AI 검수, 평가)을 별도의 모듈/서비스로 분리하는 점진적 MSA 아키텍처를 지향합니다.
데이터베이스는 데이터의 성격에 따라 RDB(MySQL)와 NoSQL(MongoDB)을 혼합하여 사용하는 <strong>Polyglot Persistence</strong> 전략을 취하고 있습니다.</p><h3>🗄️ RDB (Relational Database) - 기준 데이터</h3><ul><li><p><strong>용도</strong>: 업무 상태, 승인 워크플로우, 회원/조직 정보, 캠페인 기본 메타데이터 등 무결성과 트랜잭션이 중요한 데이터.</p></li><li><p><strong>주요 엔티티</strong>: <code>User</code>, <code>Campaign</code>, <code>Task</code>, <code>AdCheckJob</code> 등 대부분의 JPA Entity.</p></li></ul><h3>🍃 MongoDB (NoSQL) - 비정형 및 대용량 산출물</h3><ul><li><p><strong>용도</strong>: 정형 RDB에 담기 어려운 AI 분석 결과 원문, OCR/Layout 산출물, 캠페인 매칭 다각도 평가(JSON), 타 모듈 권한 확인용 Projection 데이터.</p></li><li><p><strong>주요 컬렉션</strong>: <code>evaluations</code>, <code>ad_check_analysis_results</code>, <code>campaign_projection</code>.</p></li></ul><h3>🔗 서비스 간 통신 (Kafka)</h3><ul><li><p><code>app</code> ↔ <code>aijudge</code>, <code>matching-evaluation</code> 모듈 간의 의존성을 끊기 위해 <strong>Kafka</strong> 이벤트 메시징을 사용합니다.</p></li><li><p><em>예: 캠페인 생성/멤버 변경 시 Kafka 이벤트를 발행하고, <code>aijudge</code>가 이를 구독하여 MongoDB의 <code>campaign_projection</code>에 Upsert.</em></p></li></ul><h2>🧩 2. 도메인별 데이터 모델 구조</h2><p>시스템은 크게 <strong>9개의 핵심 도메인</strong>으로 분류됩니다.</p><h3>👥 2.1. Core (사용자 및 조직)</h3><p>플랫폼의 기반이 되는 계정과 소속 정보입니다.</p><ul><li><p><strong><code>User</code></strong>: 로그인 계정 및 기본 정보 (<code>accountStatus</code>, <code>role</code> 포함).</p></li><li><p><strong><code>Organization</code></strong>: 한화생명 등 주관사(AFFILIATE) 및 외부 파트너사 정보. (<code>canCreateCampaign</code> 권한 포함).</p></li><li><p><strong><code>UserProfile</code> &amp; <code>ProfileImageHistory/Log</code></strong>: 사용자 상세 프로필 및 AI 생성 프로필 이미지 이력 관리.</p></li></ul><h3>📢 2.2. Campaign (캠페인 메타데이터)</h3><p>플랫폼의 중심이 되는 캠페인 정보와 참여자, 활동 내역입니다.</p><ul><li><p><strong><code>Campaign</code></strong>: 캠페인 마스터 정보 (상태, 기간, 목적, 태그 등).</p></li><li><p><strong><code>CampaignIntro</code></strong>: RFP(제안요청서) 형태의 상세 소개 페이지용 JSON 동적 데이터 모음.</p></li><li><p><strong><code>CampaignParticipant</code> / <code>CampaignMember</code></strong>: 캠페인에 참여 중인 조직과 개인(권한 포함).</p></li><li><p><strong><code>CampaignInvitation</code></strong>: 외부 조직 및 사용자를 캠페인에 초대하고 수락/거절하는 워크플로우.</p></li><li><p><strong><code>CampaignKpi</code></strong>: 캠페인의 주요 목표 지표 (성장, 재무, 브랜드, 운영, ESG 등 5대 범주).</p></li><li><p><strong><code>CampaignActivity</code></strong>: 캠페인 내 주요 변경사항에 대한 대시보드 피드용 활동 로그.</p></li></ul><h3>📋 2.3. Team Board (팀 보드 및 업무)</h3><p>캠페인을 실행하기 위한 작업 분할 및 일정 관리(WBS) 영역입니다.</p><ul><li><p><strong><code>MileStones</code></strong>: 캠페인 진행의 큰 단계 (예: 기획, 디자인, 배포).</p></li><li><p><strong><code>TaskParts</code></strong>: 마일스톤 내의 세부 파트/팀 구분.</p></li><li><p><strong><code>Task</code></strong>: 최하위 단위의 개별 업무 티켓 (담당자, 기한, 진행 상태 포함. 캠페인에 1급 객체로 직접 연결 가능).</p></li></ul><h3>📐 2.4. Campaign Frame (캠페인 프레임)</h3><p>마케터들이 캠페인을 쉽고 일관되게 기획할 수 있도록 돕는 템플릿입니다.</p><ul><li><p><strong><code>CampaignFrame</code></strong>: 금지/권장 표현, 톤앤매너, 필수 포함 항목, 결재 라인 가이드 등을 담은 템플릿 마스터.</p></li></ul><h3>🤝 2.5. Matching &amp; Evaluation (매칭 및 평가)</h3><p>캠페인과 파트너사 간의 조건 조율 및 AI 다각도 평가 모듈입니다.</p><ul><li><p><strong><code>PartnerBenefits</code> (RDB)</strong>: 캠페인에 제공/협의되는 파트너의 혜택 및 조건 명세 (수량, 단가, 비용 부담 등).</p></li><li><p><strong><code>evaluations</code> (MongoDB)</strong>: <code>matching-evaluation</code> 모듈에서 관리하는 데이터로, 특정 혜택/캠페인에 대한 AI의 5대 영역(고객, 수익, 비용, 운영, 브랜드) 상세 분석 JSON 결과 저장.</p></li></ul><h3>⚖️ 2.6. AI Judge (AI 판사 및 광고 검수)</h3><p>마케팅 산출물(이미지, 텍스트)의 법적/브랜드 가이드라인 위반 여부를 검수합니다.</p><ul><li><p><strong><code>AdCheckJob</code> (RDB)</strong>: <code>app</code> 모듈에서 생성 및 관리하는 AI 검수 백그라운드 작업 (진행률, 기본 상태 등).</p></li><li><p><strong><code>AdReviewRequest</code> (RDB)</strong>: 검수 완료 후 사람이 최종적으로 승인/반려(Approve/Reject)하는 결재 내역.</p></li><li><p><strong><code>ad_check_analysis_results</code> (MongoDB)</strong>: <code>aijudge</code> 모듈이 저장하는 OCR 텍스트, Layout 좌표, AI의 문구 위험도 판정 상세 Payload 문서.</p></li></ul><h3>🔔 2.7. Notification (알림)</h3><ul><li><p><strong><code>NotificationSetting</code></strong>: 사용자별 인앱, 이메일 알림 수신 동의 여부 및 항목별 설정.</p></li><li><p><strong><code>Notification</code></strong>: 개별 알림 발송 이력 및 읽음(Read) 처리 상태.</p></li></ul><h3>🔖 2.8. Reference (레퍼런스 관리)</h3><ul><li><p><strong><code>Reference</code></strong>: 마케팅 기획 시 참고할 만한 외부 링크, 이미지, 썸네일 등을 스크랩하고 태그로 분류하는 보관함.</p></li></ul><h2>🛠️ 3. 모듈(Module) 구분</h2><p>코드베이스와 런타임은 다음과 같은 논리적/물리적 모듈로 구분됩니다.</p>
모듈명 | 주요 기술 스택 | 설명
-- | -- | --
app | Spring Boot, JPA, MySQL | 플랫폼의 메인 모놀리식 서버. API 제공 및 기준(Master) 데이터 영속성 관리.
aijudge | Python/Spring, MongoDB | AI 모델(OCR, LLM)을 활용해 마케팅 소재를 검수. 결과는 MongoDB에 저장.
matching-evaluation | Spring Boot, MongoDB | 캠페인-파트너 간의 혜택을 분석하여 타당성 및 리스크를 평가하는 전담 서비스.

<h2>🔗 4. 추가 문서 링크 (바로가기)</h2><p><em>(해당 링크는 위키 내부의 하위 문서로 연결됩니다.)</em></p><ul><li><p>📄 <a href="#" title="null">REST API 명세서 (Swagger)</a></p></li><li><p>📊 <a href="#" title="null">RDB 테이블 상세 명세서 (DBML)</a></p></li><li><p>🍃 <a href="#" title="null">MongoDB Document 구조 상세 가이드</a></p></li><li><p>📡 <a href="#" title="null">Kafka Event 메시지 스펙 (Event Schema)</a></p></li></ul><!--EndFragment-->
</body>
</html>🚀 Callog 서비스 개발 위키

환영합니다! 이 문서는 Callog(캘로그) 프로젝트의 백엔드 시스템 아키텍처 및 도메인 데이터 모델을 파악하기 위한 최상위 진입점(Index)입니다.

Callog는 기업 간(B2B) 캠페인 기획, 파트너 매칭, 팀 협업(보드), 그리고 AI 기반의 광고 검수까지 지원하는 통합 마케팅 협업 플랫폼입니다.

🏗️ 1. 시스템 아키텍처 및 데이터베이스 전략

Callog는 모놀리식(Monolithic) 앱 서버를 중심으로, 특정 특화 기능(AI 검수, 평가)을 별도의 모듈/서비스로 분리하는 점진적 MSA 아키텍처를 지향합니다.
데이터베이스는 데이터의 성격에 따라 RDB(MySQL)와 NoSQL(MongoDB)을 혼합하여 사용하는 Polyglot Persistence 전략을 취하고 있습니다.

🗄️ RDB (Relational Database) - 기준 데이터

용도: 업무 상태, 승인 워크플로우, 회원/조직 정보, 캠페인 기본 메타데이터 등 무결성과 트랜잭션이 중요한 데이터.

주요 엔티티: User, Campaign, Task, AdCheckJob 등 대부분의 JPA Entity.

🍃 MongoDB (NoSQL) - 비정형 및 대용량 산출물

용도: 정형 RDB에 담기 어려운 AI 분석 결과 원문, OCR/Layout 산출물, 캠페인 매칭 다각도 평가(JSON), 타 모듈 권한 확인용 Projection 데이터.

주요 컬렉션: evaluations, ad_check_analysis_results, campaign_projection.

🔗 서비스 간 통신 (Kafka)

app ↔ aijudge, matching-evaluation 모듈 간의 의존성을 끊기 위해 Kafka 이벤트 메시징을 사용합니다.

예: 캠페인 생성/멤버 변경 시 Kafka 이벤트를 발행하고, aijudge가 이를 구독하여 MongoDB의 campaign_projection에 Upsert.

🧩 2. 도메인별 데이터 모델 구조

시스템은 크게 9개의 핵심 도메인으로 분류됩니다.

👥 2.1. Core (사용자 및 조직)

플랫폼의 기반이 되는 계정과 소속 정보입니다.

User: 로그인 계정 및 기본 정보 (accountStatus, role 포함).

Organization: 한화생명 등 주관사(AFFILIATE) 및 외부 파트너사 정보. (canCreateCampaign 권한 포함).

UserProfile & ProfileImageHistory/Log: 사용자 상세 프로필 및 AI 생성 프로필 이미지 이력 관리.

📢 2.2. Campaign (캠페인 메타데이터)

플랫폼의 중심이 되는 캠페인 정보와 참여자, 활동 내역입니다.

Campaign: 캠페인 마스터 정보 (상태, 기간, 목적, 태그 등).

CampaignIntro: RFP(제안요청서) 형태의 상세 소개 페이지용 JSON 동적 데이터 모음.

CampaignParticipant / CampaignMember: 캠페인에 참여 중인 조직과 개인(권한 포함).

CampaignInvitation: 외부 조직 및 사용자를 캠페인에 초대하고 수락/거절하는 워크플로우.

CampaignKpi: 캠페인의 주요 목표 지표 (성장, 재무, 브랜드, 운영, ESG 등 5대 범주).

CampaignActivity: 캠페인 내 주요 변경사항에 대한 대시보드 피드용 활동 로그.

📋 2.3. Team Board (팀 보드 및 업무)

캠페인을 실행하기 위한 작업 분할 및 일정 관리(WBS) 영역입니다.

MileStones: 캠페인 진행의 큰 단계 (예: 기획, 디자인, 배포).

TaskParts: 마일스톤 내의 세부 파트/팀 구분.

Task: 최하위 단위의 개별 업무 티켓 (담당자, 기한, 진행 상태 포함. 캠페인에 1급 객체로 직접 연결 가능).

📐 2.4. Campaign Frame (캠페인 프레임)

마케터들이 캠페인을 쉽고 일관되게 기획할 수 있도록 돕는 템플릿입니다.

CampaignFrame: 금지/권장 표현, 톤앤매너, 필수 포함 항목, 결재 라인 가이드 등을 담은 템플릿 마스터.

🤝 2.5. Matching & Evaluation (매칭 및 평가)

캠페인과 파트너사 간의 조건 조율 및 AI 다각도 평가 모듈입니다.

PartnerBenefits (RDB): 캠페인에 제공/협의되는 파트너의 혜택 및 조건 명세 (수량, 단가, 비용 부담 등).

evaluations (MongoDB): matching-evaluation 모듈에서 관리하는 데이터로, 특정 혜택/캠페인에 대한 AI의 5대 영역(고객, 수익, 비용, 운영, 브랜드) 상세 분석 JSON 결과 저장.

⚖️ 2.6. AI Judge (AI 판사 및 광고 검수)

마케팅 산출물(이미지, 텍스트)의 법적/브랜드 가이드라인 위반 여부를 검수합니다.

AdCheckJob (RDB): app 모듈에서 생성 및 관리하는 AI 검수 백그라운드 작업 (진행률, 기본 상태 등).

AdReviewRequest (RDB): 검수 완료 후 사람이 최종적으로 승인/반려(Approve/Reject)하는 결재 내역.

ad_check_analysis_results (MongoDB): aijudge 모듈이 저장하는 OCR 텍스트, Layout 좌표, AI의 문구 위험도 판정 상세 Payload 문서.

🔔 2.7. Notification (알림)

NotificationSetting: 사용자별 인앱, 이메일 알림 수신 동의 여부 및 항목별 설정.

Notification: 개별 알림 발송 이력 및 읽음(Read) 처리 상태.

🔖 2.8. Reference (레퍼런스 관리)

Reference: 마케팅 기획 시 참고할 만한 외부 링크, 이미지, 썸네일 등을 스크랩하고 태그로 분류하는 보관함.

🛠️ 3. 모듈(Module) 구분

코드베이스와 런타임은 다음과 같은 논리적/물리적 모듈로 구분됩니다.

모듈명

주요 기술 스택

설명

app

Spring Boot, JPA, MySQL

플랫폼의 메인 모놀리식 서버. API 제공 및 기준(Master) 데이터 영속성 관리.

aijudge

Python/Spring, MongoDB

AI 모델(OCR, LLM)을 활용해 마케팅 소재를 검수. 결과는 MongoDB에 저장.

matching-evaluation

Spring Boot, MongoDB

캠페인-파트너 간의 혜택을 분석하여 타당성 및 리스크를 평가하는 전담 서비스.

🔗 4. 추가 문서 링크 (바로가기)

(해당 링크는 위키 내부의 하위 문서로 연결됩니다.)

📄 [REST API 명세서 (Swagger)](https://github.com/beyond-sw-camp/be24-fin-magamFairy-callog/wiki/_new#)

📊 [RDB 테이블 상세 명세서 (DBML)](https://github.com/beyond-sw-camp/be24-fin-magamFairy-callog/wiki/_new#)

🍃 [MongoDB Document 구조 상세 가이드](https://github.com/beyond-sw-camp/be24-fin-magamFairy-callog/wiki/_new#)

📡 [Kafka Event 메시지 스펙 (Event Schema)](https://github.com/beyond-sw-camp/be24-fin-magamFairy-callog/wiki/_new#)