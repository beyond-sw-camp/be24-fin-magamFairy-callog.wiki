<html><body>
<!--StartFragment-->
<h1 data-pm-slice="0 0 []">🚀 Callog 서비스 개발 위키</h1><p>환영합니다! 이 문서는 <strong>Callog(캘로그)</strong> 프로젝트의 백엔드 시스템 아키텍처 및 도메인 데이터 모델을 파악하기 위한 최상위 진입점(Index)입니다.</p><p>Callog는 기업 간(B2B) 캠페인 기획, 파트너 매칭, 팀 협업(보드), 그리고 AI 기반의 광고 검수까지 지원하는 통합 마케팅 협업 플랫폼입니다.</p>

<h2>🏗️ 1. 시스템 아키텍처 및 데이터베이스 전략</h2>
<p>Callog는 모놀리식(Monolithic) 앱 서버를 중심으로, 특정 특화 기능(AI 검수, 평가)을 별도의 모듈/서비스로 분리하는 점진적 MSA 아키텍처를 지향합니다.
데이터베이스는 데이터의 성격에 따라 RDB(MySQL)와 NoSQL(MongoDB)을 혼합하여 사용하는 <strong>Polyglot Persistence</strong> 전략을 취하고 있습니다.</p>
<h3>🗄️ RDB (Relational Database) - 기준 데이터</h3><ul><li><p><strong>용도</strong>: 업무 상태, 승인 워크플로우, 회원/조직 정보, 캠페인 기본 메타데이터 등 무결성과 트랜잭션이 중요한 데이터.</p></li><li><p><strong>주요 엔티티</strong>: <code>User</code>, <code>Campaign</code>, <code>Task</code>, <code>AdCheckJob</code> 등 대부분의 JPA Entity.</p></li></ul><h3>🍃 MongoDB (NoSQL) - 비정형 및 대용량 산출물</h3><ul><li><p><strong>용도</strong>: 정형 RDB에 담기 어려운 AI 분석 결과 원문, OCR/Layout 산출물, 캠페인 매칭 다각도 평가(JSON), 타 모듈 권한 확인용 Projection 데이터.</p></li><li><p><strong>주요 컬렉션</strong>: <code>evaluations</code>, <code>ad_check_analysis_results</code>, <code>campaign_projection</code>.</p></li></ul><h3>🔗 서비스 간 통신 (Kafka)</h3><ul><li><p><code>app</code> ↔ <code>aijudge</code>, <code>matching-evaluation</code> 모듈 간의 의존성을 끊기 위해 <strong>Kafka</strong> 이벤트 메시징을 사용합니다.</p></li><li><p><em>예: 캠페인 생성/멤버 변경 시 Kafka 이벤트를 발행하고, <code>aijudge</code>가 이를 구독하여 MongoDB의 <code>campaign_projection</code>에 Upsert.</em></p></li></ul>

<h2>🧩 2. 도메인 개요</h2><p>시스템은 크게 <strong>8개의 핵심 도메인</strong>으로 분류됩니다.</p>
<h3>👥 2.1. Core (사용자 및 조직)</h3>
<p>플랫폼의 기반이 되는 계정과 소속 정보입니다.</p>
<h3>📢 2.2. Campaign (캠페인 메타데이터)</h3>
<p>플랫폼의 중심이 되는 캠페인 정보와 참여자, 활동 내역입니다.</p>
<h3>📋 2.3. Team Board (팀 보드 및 업무)</h3>
<p>캠페인을 실행하기 위한 작업 분할 및 일정 관리(WBS) 영역입니다.</p>
<h3>📐 2.4. Campaign Frame (캠페인 프레임)</h3>
<p>마케터들이 캠페인을 쉽고 일관되게 기획할 수 있도록 돕는 템플릿입니다.</p>
<h3>🤝 2.5. Matching &amp; Evaluation (매칭 및 평가)</h3>
<p>캠페인과 파트너사 간의 조건 조율 및 AI 다각도 평가 모듈입니다.</p>
<h3>⚖️ 2.6. AI Judge (AI 판사 및 광고 검수)</h3>
<p>마케팅 산출물(이미지, 텍스트)의 법적/브랜드 가이드라인 위반 여부를 검수합니다.</p>
<h3>🔔 2.7. Notification (알림)</h3>
<p>각종 작업의 완료 여부, 업무 진행 사항 업데이트등을 이용자에게 알려줍니다.</p>
<h3>🔖 2.8. Reference (레퍼런스 관리)</h3>
<p>마케팅 산출물에 사용할 수 있는 다양한 레퍼런스를 저장하고 관리합니다.</p>

<h2>🛠️ 3. 모듈(Module) 구분</h2><p>코드베이스와 런타임은 다음과 같은 논리적/물리적 모듈로 구분됩니다.</p>

| 모듈명 | 주요 기술 스택 | 설명 |
| -- | -- | -- |
| app | Spring Boot, JPA, MySQL | 플랫폼의 메인 모놀리식 서버. API 제공 및 기준(Master) 데이터 영속성 관리. |
| aijudge | Python/Spring, MongoDB | AI 모델(OCR, LLM)을 활용해 마케팅 소재를 검수. 결과는 MongoDB에 저장. |
| matching-evaluation | Spring Boot, MongoDB | 캠페인-파트너 간의 혜택을 분석하여 타당성 및 리스크를 평가하는 전담 서비스. |
 
<h2>🔗 4. 추가 문서 링크 (바로가기)</h2><p><em>(해당 링크는 위키 내부의 하위 문서로 연결됩니다.)</em></p>
<ul>
<li><p>📊 <a href="https://beyond-sw-camp.github.io/be24-fin-magamFairy-callog/table_definition.html" target="_blank" rel="noopener noreferrer" title="ERD">RDB(MariaDB) ERD</a></p></li>
<li><p>📊 <a href="https://beyond-sw-camp.github.io/be24-fin-magamFairy-callog/erd.html" target="_blank" rel="noopener noreferrer" title="RDB_DEFINITION">RDB(MariaDB) 테이블 명세서</a></p></li>
<li><p>🍃 <a href="https://beyond-sw-camp.github.io/be24-fin-magamFairy-callog/mongodb_definition.html" target="_blank" rel="noopener noreferrer" title="NOSQL_DEFINITION">NoSQL(MongoDB) 테이블 명세서</a></p></li>
</ul>
<!--EndFragment-->
</body>
</html>