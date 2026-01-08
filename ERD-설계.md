# ERD

### [ERD Cloud](https://www.erdcloud.com/d/Nf7vn8YzZtsCQNvgZ)

## 공통

### ENUM 타입을 사용하지 않는 이유

- ENUM 타입은 DBMS 마다 호환이 되지 않기 때문에 마이그레이션에 어려움이 있습니다.
- 애플리케이션 레벨에서도 enum을 사용하면 데이터를 중복해서 관리(추가, 수정, 삭제)해야 하기 때문에 애플리케이션 레벨에서만 관리하는 게 더 편리하다고 판단했습니다.

### PK를 BIGINT, AUTO_INCREMENT 로 통일한 이유

- 32비트 INT 타입은 약 21억 (UNSIGNED의 경우 42억) 을 넘어가면 데이터를 추가 할 수 없기 때문에 미리 타입을 넉넉하게 잡았습니다.
- 공간을 모두 활용하면서 id를 구분하기 위해서 AUTO_INCREMENT를 사용했습니다.

# 회원 도메인

<details>
<summary><b>user 테이블</b> ✅</summary>

<p>사용자 정보 저장 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 유저 식별 번호
nickname | VARCHAR(15) | NOT NULL |   | 닉네임
exp | BIGINT | NOT NULL | 0 | 누적 획득 경험치
league_id | BIGINT | NOT NULL |   | FK(league) 소속 리그
streak | INT | NOT NULL | 0 | 연속 문제 해결 일 수
solved_cnt | INT | NOT NULL | 0 | 누적 해결 문제 수
solving_cnt | INT | NOT NULL | 0 | 도전 중인 문제 수
avatar_id | BIGINT | NULL |   | FK(avatar) 사용중인 프로필 아바타
streak_color | VARCHAR(20) | NOT NULL |   | 스트릭 색상 설정 상태. ENUM('BLUE','RED','GREEN','YELLOW','PURPLE')
daily_goal | VARCHAR(20) | NOT NULL |   | 일일 문제 해결 목표. ENUM('1','3','5')
init_level | VARCHAR(20) | NOT NULL |   | 초기 설문 결과로 설정된 초기 사용자 실력 수준. 문제 풀이 데이터가 없는 사용자의 초기 상태에서 문제 추천을 위해 사용. ENUM('newbie','pupil','specialist','expert','master')
is_deleted | BOOLEAN | NOT NULL | FALSE | soft delete
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성 일시
updated_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 최근갱신 시간
deleted_at | TIMESTAMP | NULL |   | 탈퇴 일시
last_access | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 최종 접속 시간



### solved_cnt, solving_cnt, league_id 반정규화
- 메인페이지, 마이페이지 상에서 자주 조회되는 정보의 반정규화를 해 DB 접근 수를 감축
- league_id 의 경우 새로 회원가입한 유저는 리더보드 테이블에 정보가 존재하지 않기 때문에 user 테이블에서 관리.

### 인덱스

1. (is_deleted, last_access)
    - 전체 활성 유저 조회.
    - 활성 기준은 `is_deleted != FALSE and last_access + activate_thresold ≥ CURRENT_TIME`
    - `acitivate_threshold` 는 1MONTH 로 설정하고 추후 조절 예정

</details>

<details>
<summary><b>social_login 테이블</b> ✅</summary>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
user_id | BIGINT | NOT NULL |   | FK(user)
provider_name | VARCHAR(20) | NOT NULL |   | 소셜 로그인 제공 플랫폼
provider_user_id | VARCHAR(255) | NOT NULL |   | 소셜 로그인 인증
is_deleted | BOOLEAN | NOT NULL | FALSE  | 소셜 로그인 수단 제거 여부
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성 일시
update_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 수정 일시
deleted_at | TIMESTAMP | NULL |   | 소셜 로그인 수단 제거 일시

**소셜로그인 테이블 분리**

- 기획에서 카카오 소셜 로그인 이외의 로그인 수단 제공하지 않고 있지만 추후 로그인 수단의 확장성을 고려하여 user table 과 분리. 동일 사용자가 다른 소셜로그인(이메일)로 로그인 할 경우 어떻게 처리 할지 정책, 구현의 고려사항이 있음.

### 인덱스

1. (provider_name, provider_user_id)
    - 소셜 로그인 정보로 user_id 를 찾음.

</details>

<details>
<summary><b>refresh_token 테이블</b> ✅</summary>


이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
user_id | BIGINT | NOT NLL |   | FK(user)
token_value | VARCHAR(255) | NOT NULL |   | 토큰 정보
expires_at | TIMESTAMP | NOT NULL |   | 토큰 만료 시간

**리프레시 토큰의 서버 측 저장**

- 무효화, 재사용 탐지를 위함.
- 추후 redis로 이관 또는 복합사용 예정.

### 인덱스

1. (expires_at)
    - 만료된 토큰 주기적 정리(Cron) 를 빠르게 하기 위함
    - `WHERE expires_at < NOW()` 를 빠르게 스캔하기 위해 사용.

</details>

<details>
<summary><b>avatar 테이블</b> ✅</summary>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
name | VARCHAR(10) | NOT NULL |   |  

**아바타 이미지 파일 또는 파일 url 이 테이블에 없음**

- 유저가 사용가능한 아바타의 종류가 몇 없기 때문에 css에 모든 아바타 이미지를 함께 보내 프런트에서 그리도록 처리. (아바타 6종으로 기획)
</details>

# 문제 도메인

<details>
<summary><b>problem 테이블</b></summary>

<p>코딩 테스트 문제 정보와 AI 챗봇이 활용할 답변 가이드를 저장하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 문제 고유 식별자
title | VARCHAR(255) | NOT NULL |   | 문제 제목
content | TEXT | NOT NULL |   | 문제 본문(마크다운 형식)
level | TINYINT | NOT NULL |   | 문제 난이도 (1, 2, 3, 4, 5)
answer_guide | JSON | NOT NULL |   | AI 챗봇이 활용할 답변 가이드


<h3>타입 선택 이유</h3>
<ul>
<li>level: 값 범위가 1 ~ 5로 고정이므로 공간 효율이 좋은 TINYINT를 선택함. 애플리케이션 레벨에서 ENUM으로 관리할 예정임.</li>
<li>content: 단순 렌더링 용도이기 때문에 마크다운 형식으로 저장하기 위해 TEXT를 선택함.</li>
<li>answer_guide:
<ul>
<li>
<p>문제 상세 조회 시에만 필요한 데이터로, 테이블 분리 시 JOIN 비용과 쿼리 복잡성만 증가한다고 판단했습니다.</p>
</li>
<li>
<p>answer_guide 예시 데이터</p>
<pre><code class="language-json">{
	[
		{
		  &quot;paragraph_type&quot;: &quot;BACKGROUND&quot;,
		  &quot;original_text&quot;: &quot;준규가 가지고 있는 동전은 총 N종류이고, 각각의 동전을 매우 많이 가지고 있다.&quot;,
		  &quot;correct_content&quot;: &quot;동전 종류 N개와 각 동전의 개수는 무한함&quot;, // 요약카드 정답
		  &quot;essential_keywords&quot;: [&quot;N종류&quot;, &quot;개수 무한&quot;]            // llm 응답 도움 키워드
		},
		{
		  &quot;paragraph_type&quot;: &quot;CONSTRAINT&quot;,
		  &quot;original_text&quot;: &quot;첫째 줄에 N과 K가 주어진다. (1 ≤ N ≤ 10, 1 ≤ K ≤ 100,000,000)&quot;,
		  &quot;correct_content&quot;: &quot;N은 10 이하, K는 1억 이하의 자연수&quot;,
		  &quot;essential_keywords&quot;: [&quot;N &lt;= 10&quot;, &quot;K &lt;= 100,000,000&quot;]
		}
	]
}
</code></pre>
</li>
</ul>
</li>
</ul>
<h3>인덱스</h3>
<ol>
<li>(level)
<ol>
<li>난이도로 문제를 필터링할 때 사용함.</li>
</ol>
</li>
<li>full-text (title)
<ol>
<li>제목으로 문제를 검색할 때 사용함.</li>
<li>‘%keyword%’ 형태로 조회해야 하는데, LIKE 검색 시 인덱스를 사용하지 못하므로 full-text 인덱스가 필요하다고 판단함.</li>
</ol>
</li>
</ol>
<h3>향후 확장성</h3>
<ul>
<li>문제 본문을 S3 등의 객체 저장소에 저장
<ul>
<li>문제 수가 늘어남에 따라 용량아 크게 증가할 것으로 예상되어, 추후 문제 본문(content)은 S3 등의 객체 저장소에 저장하는 방향으로 생각중임.</li>
</ul>
</li>
</ul>
<!-- notionvc: 157a7e55-8eae-48b8-b389-7d69ab7f755c -->

</details>

<details>
<summary><b>quiz 테이블</b></summary>

<h3>quiz</h3>
<p>문제별 퀴즈 정보를 저장하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 퀴즈 고유 식별자
problem_id | BIGINT | NOT NULL |   | FK(problem), 문제 ID
question | VARCHAR(255) | NOT NULL |   | 퀴즈 질문
choice | JSON | NOT NULL |   | 객관식 선지
sequence | INT | NOT NULL |   | 문제 내 퀴즈 순서


<h3>인덱스</h3>
<ol>
<li>(problem_id, sequence)</li>
</ol>
<h3>타입 선택 이유</h3>
<ul>
<li>choice: 조회 성능, 쿼리 단순성의 이점이 있으며, 퀴즈에 종속되어 있는 정적 데이터 조회를 위해 별도의 테이블로 분리해서 사용할 이유를 찾지 못했다.
<ul>
<li>
<p>choice 예시 데이터</p>
<pre><code class="language-json">{
	&quot;choice&quot;: [&quot;abc&quot;, &quot;def&quot;, &quot;ghi&quot;],
	&quot;ans&quot;: 0,
}
</code></pre>
</li>
</ul>
</li>
</ul>
</details>

<details>
<summary><b>summary_card 테이블</b></summary>

<p>문제별 요약 카드 정보를 저장하는 테이블</p>
<p>요약 카드는 문제 독해 능력을 파악하는 퀴즈</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
problem_id | BIGINT | NOT NULL |   | FK(problem), 문제 ID
choice | JSON | NOT NULL |   | 요약 카드 선지


<h3>인덱스</h3>
<ol>
<li>(problem_id)</li>
</ol>
<h3>타입 선택 이유</h3>
<ul>
<li>choice: 조회 성능, 쿼리 단순성의 이점이 있으며, 요약 카드에 종속되어 있는 정적 데이터 조회를 위해 별도의 테이블로 분리해서 사용할 이유를 찾지 못했다.
<ul>
<li>
<p>choice 예시 데이터</p>
<pre><code class="language-json">{
	[
	{&quot;tag_id&quot; : 0, &quot;choice&quot;: [&quot;abc&quot;, &quot;def&quot;, &quot;ghi&quot;], &quot;ans&quot;: 3,},
	{&quot;tag_id&quot; : 1, &quot;choice&quot;: [&quot;abc&quot;, &quot;def&quot;, &quot;ghi&quot;], &quot;ans&quot;: 2,},
	{&quot;tag_id&quot; : 2, &quot;choice&quot;: [&quot;abc&quot;, &quot;def&quot;, &quot;ghi&quot;], &quot;ans&quot;: 1,},
	{&quot;tag_id&quot; : 3, &quot;choice&quot;: [&quot;abc&quot;, &quot;def&quot;, &quot;ghi&quot;], &quot;ans&quot;: 0,}
	]
}
</code></pre>
</li>
</ul>
</li>
</ul>

</details>

<details>
<summary><b>algorithm_tag_template 테이블</b></summary>

<p>알고리즘 유형을 저장하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
name | VARCHAR(100) | NOT NULL, UNIQUE |   | 알고리즘 유형 이름


<h3>인덱스</h3>
<ul>
<li>(name)
<ul>
<li>알고리즘 유형으로 문제를 필터링할 때 사용함.</li>
</ul>
</li>
</ul>

</details>

<details>
<summary><b>problem_algorithm_tag 테이블</b></summary>

<p>문제별 알고리즘 유형을 저장하는 테이블</p>

<p>problem 테이블과 algorithm_tag_template 테이블의 다대다 관계를 해소하는 중간 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
problem_id | BIGINT | NOT NULL |   | FK(problem), 문제 ID
algorithm_tag_id | BIGINT | NOT NULL |   | FK(algorithm_type), 알고리즘 유형 ID


</details>


<details>
<summary><b>quiz_tag_template 테이블</b></summary>

<p>퀴즈 유형을 저장하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
name | VARCHAR(100) | NOT NULL |   | 퀴즈 유형 이름

</details>


<details>
<summary><b>quiz_tag 테이블</b></summary>

<p>퀴즈와 퀴즈 유형의 N:N 관계를 위한 중간 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
quiz_id | BIGINT | NOT NULL |   | FK(quiz), 퀴즈 ID
quiz_tag_id | BIGINT | NOT NULL |   | FK(quiz_tag_template), 퀴즈 유형 ID

### 인덱스

1. (quiz_id)

</details>


<details>
<summary><b>summary_card_tag_template 테이블</b></summary>

<p>요약 카드 문항 유형을 저장하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
name | VARCHAR(100) | NOT NULL |   | 요약 카드 문항 유형 이름


</details>


<details>
<summary><b>popular_problem_ranking 테이블</b></summary>

<p>지난 1시간 동안 가장 많이 조회된 문제를 저장하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
problem_id | BIGINT | NOT NULL |   | FK(problem), 문제 ID
calculated_at | TIMESTAMP | NOT NULL |   | 집계 기준 시각

### 인덱스

1. (calculated_at)
    - 가장 최근 선정된 문제를 조회해서 메인페이지에 보여줌.

</details>

# 학습 도메인


<details>
<summary><b>problem_submit_history 테이블</b></summary>

<p>사용자의 문제 제출 이력을 저장하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 문제 제출 이력 고유 식별자
user_id | BIGINT | NOT NULL |   | FK(user), 제출한 사용자 ID
problem_id | BIGINT | NOT NULL |   | FK(problem), 문제 ID
result | VARCHAR(20) | NOT NULL |   | 제출 결과 (PASSED, FAILED),
submitted_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 제출 시각


<h3>인덱스 사용 X</h3>
<ul>
<li>쓰기 중심</li>
</ul>

</details>


<details>
<summary><b>quiz_submit_history 테이블</b></summary>

<p>사용자의 퀴즈 제출 이력을 저장하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 퀴즈 제출 이력 고유 식별자
user_id | BIGINT | NOT NULL |   | FK(user), 제출한 사용자 ID
quiz_id | BIGINT | NOT NULL |   | FK(quiz), 퀴즈 ID
result | VARCHAR(20) | NOT NULL |   | 제출 결과 (PASSED, FAILED),
submitted_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 제출 시각

</details>


<details>
<summary><b>summary_card_submit_history 테이블</b></summary>

<p>사용자의 요약 카드 제출 이력을 저장하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 요약 카드 제출 이력 고유 식별자
user_id | BIGINT | NOT NULL |   | FK(user), 제출한 사용자 ID
summary_card_id | BIGINT | NOT NULL |   | FK(summary_card), 요약 카드 ID
summary_card_tag_template_id | BIGINT | NOT NULL |   | FK(summary_card_tag_template), 요약 카드 문항 유형 ID
result | VARCHAR(20) | NOT NULL |   | 제출 결과 (PASSED, FAILED),
submitted_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 제출 시각

</details>

<details>
<summary><b>chatbot_message_history 테이블</b></summary>


이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 식별자
user_id | BIGINT | NOT NULL |   | FK(user), 회원 ID
problem_id | BIGINT | NOT NULL |   | FK(problem), 문제 ID
ai_message | VARCHAR(500) | NULL |   | AI가 보낸 메시지
user_message | VARCHAR(500) | NULL |   | 회원이 보낸 메시지
node | VARCHAR(20) | NOT NULL |   | ENUM(BACKGROUND, GOAL, RULE, CONSTRAINT)
send_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 전송 일시


<ul>
<li>AI가 보낸 메시지 → user_message = NULL</li>
<li>유저가 보낸 메시지 → ai_message = NULL</li>
<li>마이페이지 내 AI 분석 리포트 생성을 위한 데이터로 활용.</li>
<li>node (대화 단계, 풀이 단계) 정보를 포함.</li>
</ul>
<p><strong>인덱싱</strong></p>
<ol>
<li>(user_id, send_at)
<ul>
<li>유저와 챗봇의 대화 히스토리를 시간 순으로 AI에게 전달.</li>
</ul>
</li>
</ol>

</details>


<details>
<summary><b>bookmark 테이블</b></summary>

<p>사용자가 북마크한 문제를 저장하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
user_id | BIGINT | NOT NULL |   | FK(user), 사용자 ID
problem_id | BIGINT | NOT NULL |   | FK(problem), 문제 ID
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성 시각


</details>

# 리더보드 도메인

<details>
<summary><b>leaderboard 테이블</b></summary>

<p>사용자의 주간 경험치 획득량을 실시간으로 업데이트 하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
season_id | BIGINT | NOT NULL |   | 시즌(주차) 정보
user_id | BIGINT | NOT NULL |   | FK(user)
group_id | BIGINT | NOT NULL |   | FK(group) 소속 그룹
weekly_exp | BIGINT | NOT NULL | 0 | 주간 경험치 획득량
updated_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |  
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |  

- UNIQUE(season_id, user_id) .
- 주간 시작 시점 전체 활성 유저의 league_id 정보를 토대로 그룹을 배정하고 리더보드 테이블에 insert.
- weekly_exp : 유저의 이번주 획득 exp를 트래킹 해서 저장. 메인페이지에서 노출.
- weekly_exp 이외에는 생성 이후 업데이트 되는 컬럼이 없기 때문에 updated_at은 유저가 마지막으로 경험치를 획득한 시간이 된다.
- 주기적(1시간 간격)으로 스냅샷을 저장.
- 시즌 중간 새로 회원가입한 유저는 다음 시즌 시작 전까지 리더보드 테이블에서 조회되지 않음

### 인덱스

1. (season_id, user_id)
    - 스냅샷 생성을 위해 이번 시즌(주차) 모든 참여자 정보를 조회.
    - 유저의 주간 획득 경험치량을 조회, 업데이트

</details>

<details>
<summary><b>snapshot table 공통 사항</b></summary>

- updated_at은 snapshot 시점의 원본 리더보드 updated_at. 스냅샷 테이블은 INSERT only.
- snapshot의 weekly_exp는 스냅샷 시점의 weekly_exp 이므로 메인페이지에서 보여주는 weekly_exp는 원본 리더보드에서 조회해야함.
- PK(snapshot_id, user_id) 복합키 사용 : 테이블에 INSERT/SELECT 이외의 커리가 사용되지 않으며 스냅샷을 참조하는 테이블이 존재하지 않음.
- 주기적으로(1시간) 원본 리더보드에서 `season_id is current_season_id` 인 row를 조회, DENSE_RANK 를 통해 순위를 붙여 스냅샷 테이블에 INSERT.
- 순위 정렬 기준은 `weekly_exp DESC, updated_at ASC, user_id ASC`
- 스냅샷 테이블에는 FK를 걸지 않음 : INSERT 속도가 빨라짐, 테이블 크기가 커질 경우 파티셔닝 하기 용이함.

</details>

<details>
<summary><b>global_leaderboard_snapshot 테이블</b></summary>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
snapshot_id | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |  PK. 스냅샷 시점
user_id | BIGINT | NOT NULL |   | PK. 사용자 ID
weekly_exp | BIGINT | NOT NULL |   |  스냅샷 시점 주간 경험치
updated_at | TIMESTAMP | NOT NULL |   |  원본 leaderboard.updated_at
place_global | BIGINT | NOT NULL |   |  전체 순위


### 초기화

- 전체 유저에 대해 rank 해서 place_global 을 채움.

### 인덱스

1. (snapshot_id, place_global)
</details>

<details>
<summary><b>league_leaderboard_snapshot 테이블</b></summary>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
snapshot_id | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |  PK. 스냅샷 시점
user_id | BIGINT | NOT NULL |   | PK. 사용자 ID
league_id | BIGINT | NOT NULL |   |  소속 리그
weekly_exp | BIGINT | NOT NULL |   |  스냅샷 시점 주간 경험치
updated_at | TIMESTAMP | NOT NULL |   |  원본 leaderboard.updated_at
place_league | BIGINT | NOT NULL |   |  리그 순위

### 초기화

- 각 league 에 대해 `league_id is target_league_id` rank 해서 place_league 을 채움.

### 인덱스

1. (snapshot_id, league_id, place_league)
</details>

<details>
<summary><b>group_leaderboard_snapshot 테이블</b></summary>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
snapshot_id | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |  PK. 스냅샷 시점
user_id | BIGINT | NOT NULL |   | PK. 사용자 ID
group_id | BIGINT | NOT NULL |   |  소속 그룹
weekly_exp | BIGINT | NOT NULL |   |  스냅샷 시점 주간 경험치
updated_at | TIMESTAMP | NOT NULL |   | 원본 leaderboard.updated_at
place_group | BIGINT | NOT NULL |   |  그룹 순위

- 주간 종료시 그룹 리더보드 스냅샷 결과를 바탕으로 각 유저의 userDB의 league_id 업데이트.

### 초기화

- 각 group 에 대해 `group_id is target_group_id` rank 해서 place_group 을 채움.

### 인덱스

1. (snapshot_id, group_id, place_group)

</details>


<details>
<summary><b>season 테이블</b></summary>

<p>시즌(주차) 정보 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
starts_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 주차 시작 시간
ends_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP+1WEEK | 주차 종료 시간

</details>


<details>
<summary><b>league 테이블</b></summary>

<p>리그 정보 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
name | VARCHAR(20) | NOT NULL |   | 리그 명칭 

### 리그를 enum이 아닌 테이블로 관리하는 이유
- 추후 리그의 명칭, 단계 수 등의 개편이 있을 수 있음.

</details>


<details>
<summary><b>group 테이블</b></summary>

<p>그룹 정보 테이블</p>
<p>매 시즌(주차) 시작 마다 그룹들이 생성되며 각 그룹은 같은 리그에 소속된 유저 약 50명을 포함.</p>
- 리그별 그룹 크기는 추후 조정 가능.

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
season_id | BIGINT | NOT NULL |   | FK
league_id | BIGINT | NOT NULL |   | FK
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |  

</details>

<details>
<summary><b>leaderboard_snapshot_run 테이블</b></summary>

<p>리더보드 스냅샷 헤더 (FK 없음)</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
season_id | BIGINT | NOT NULL | | 
snapshot_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | snapshot 생성 시간

### 인덱스
1. (season_id, snapshot_at) : 히스토리 관리

<h3>snapshot_at을 사용하지 않고 테이블로 분리한 이유</h3>
- 3종의 스냅샷의 동일 시점을 보장
- 시간 정보는 정밀도, 타임존, 표현 형식 등의 이슈로 PK로 쓰기 적합하지 않음.
- 필요시 leaderboard_snapshot_run 테이블에 재시도 로직을 위한 status 컬럼이나 로깅을 위한 row_count 등의 기록 컬럼을 추가하고 아카이빙 할 수 있음.

</details>


# 채팅 도메인

<details>
<summary><b>chat_room 테이블</b> ✅</summary>

<p>채팅방의 정보를 관리하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
title | VARCHAR(100) | NOT NULL |   | 채팅방 제목
password | VARCHAR(100) |   |   | 비공개 방 비밀번호
participant_count | INT | NOT NULL |   | 참가자 수
last_message_id | BIGINT |   |   | 최신 메시지 ID
last_message_preview | VARCHAR(50) |   |   | 최신 메시지 미리 보기
last_message_at | TIMESTAMP |   |   | 최신 채팅 시각
is_deleted | BOOLEAN | NOT NULL |   | 삭제 여부
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성 시각
updated_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 수정 시각
deleted_at | TIMESTAMP |   |   | 삭제 시각


<h3>반정규화 목적</h3>
<ul>
<li>채팅방 목록은 조회 빈도가 매우 높음. 따라서 목록 조회 시 복잡한 JOIN, COUNT, 정렬 연산을 최소화하기 위해 파생 데이터를 반정규화하여 저장함.</li>
<li><code>participant_count</code> :
<ul>
<li>채팅방 목록에서 참가자 수를 표시하기 위해 매번 <code>chat_room_participant</code> 테이블을 집계하는 비용을 제거</li>
</ul>
</li>
<li><code>last_message_id, last_message_preview, last_message_at</code> :
<ul>
<li>채팅방 목록에서 최신 메시지 표시 및 최신 채팅 순 정렬을 위해 <code>chat_message</code> 테이블에 대한 JOIN 또는 서브쿼리 없이 단일 테이블을 조회</li>
</ul>
</li>
</ul>
<h3>인덱스 전략</h3>
<ol>
<li>(<code>is_deleted</code>, <code>last_message_at DESC</code>, <code>last_message_id DESC</code>)
<ol>
<li>존재하는 채팅방 목록을 최신 채팅 순으로 정렬할 때 사용</li>
</ol>
</li>
</ol>
<h3>향후 확장 요소</h3>
<ol>
<li>채팅방 검색 시 사용할 FULLTEXT INDEX 생성
<ol>
<li>초기에는 채팅방 수가 많지 않아 검색 성능이 비교적 중요하지 않고, 오히려 쓰기 비용만 늘어난다고 판단</li>
<li>채팅방 수 증가로 인해 LIKE 기반 검색 성능이 병목이 되는 시점에 FULLTEXT INDEX를 도입할 예정</li>
</ol>
</li>
</ol>

</details>

<details>
<summary><b>chat_participant 테이블</b> ✅</summary>

<p>채팅방 참가자 정보를 관리하는 테이블</p>



이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
user_id | BIGINT | NOT NULL |   | FK(user), 참가자 ID
chat_room_id | BIGINT | NOT NULL |   | FK(chat_room), 참가한 채팅방 ID
last_read_message_id | BIGINT |   |   | 사용자가 채팅방에서 마지막으로 읽은 메시지 ID
is_joined | BOOLEAN | NOT NULL |   | 입장 여부
joined_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 입장 시각
leaved_at | TIMESTAMP |   |   | 퇴장 시각


<h3>반정규화 목적</h3>
<ul>
<li>채팅방 목록 조회 빈도가 매우 높음. 따라서 <code>chat_message</code> 테이블을 매번 조회하여 최신 메시지 읽음 여부를 계산하지 않도록 파생 데이터를 반정규화하여 저장함.</li>
<li><code>last_read_message_id</code> :
<ul>
<li>채팅방 목록 조회 시, <code>chat_message</code> 테이블에 대한 COUNT, ORDER BY, 서브쿼리 없이 <code>chat_room.last_message_id</code> 와의 단순 비교만으로 읽음 여부를 O(1)에 판단 가능</li>
<li>읽지 않은 메시지 수를 직접 저장하는 방법에 비해 동시성 문제 및 정합성 관리 비용을 최소화</li>
</ul>
</li>
</ul>
<h3>UNIQUE 제약</h3>
<ol>
<li>(<code>user_id</code>, <code>chat_room_id</code>)
<ol>
<li>한 사용자는 동일 채팅방에 동시에 한 번만 입장 가능</li>
</ol>
</li>
</ol>
<h3>인덱스 전략</h3>
<ol>
<li>(<code>user_id</code>, <code>is_joined</code>, <code>chat_room_id</code>)
<ol>
<li>사용자가 입장한 채팅방 목록을 조회할 때 사용</li>
</ol>
</li>
</ol>
<h3>향후 확장 요소</h3>
<ol>
<li>읽음 여부가 아닌 읽지 않은 메시지 수를 조회
<ol>
<li>현재는 채팅방 목록 조회 시 복잡한 연산을 최소화하기 위해 단순히 최신 메시지 읽음 여부만 제공하고 있음</li>
<li>추후 Redis 등의 캐시 저장소 도입 시 사용자의 채팅방별 읽지 않은 메시지 수를 제공할 수 있을 것으로 기대</li>
</ol>
</li>
</ol>

</details>

<details>
<summary><b>chat_message 테이블</b> ✅</summary>

<p>채팅방 내 메시지 정보를 관리하는 테이블</p>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
user_id | BIGINT | NOT NULL |   | FK(user), 작성자 ID
chat_room_id | BIGINT | NOT NULL |   | FK(chat_room), 채팅방 ID
content | VARCHAR(500) | NOT NULL |   | 메시지 내용
is_deleted | BOOLEAN | NOT NULL |   | 삭제 여부
send_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 전송 시각
updated_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 수정 시각
deleted_at | TIMESTAMP |   |   | 삭제 시각


<h3>인덱스 전략</h3>
<ol>
<li>(<code>chat_room_id</code>, <code>id DESC</code>)
<ol>
<li>채팅방 내 메시지를 최신순으로 조회할 때 사용</li>
</ol>
</li>
</ol>
<h3>향후 확장 요소</h3>
<ol>
<li>메시지를 읽지 않은 참가자 수 조회
<ol>
<li>현재는 메시지를 읽지 않은 참가자 수를 조회하려면 메시지(N)마다 참가자(M)를 대상으로 <code>chat_room_participant</code> 테이블에 대한 COUNT 연산이 발생 ⇒ O(N*M)</li>
<li>추후 Redis 등의 캐시 저장소 도입 시 메시지 단위로 읽지 않은 참가자 수를 메모리에서 관리함으로써, 반복적인 COUNT 연산을 제거하고 실시간 집계를 효율적으로 처리할 수 있을 것으로 기대</li>
</ol>
</li>
</ol>

</details>


# 퀘스트 도메인

<details>
<summary><b>quest_template 테이블</b></summary>

유저에게 발급할 퀘스트 테이블

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
title | VARCHAR(255) | NOT NULL |   | 퀘스트 이름
requirements | JSON | NOT NULL |   | 퀘스트 완료 조건
reward | INT | NOT NULL |   | 보상이 복합적으로 구성되는 경우 추후 테이블 분리 가능.
type | ENUM('NONE', 'DAILY', 'WEEKLY', 'SURPRISE') | NOT NULL | ‘NONE’ | 퀘스트 유형
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |  
update_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |  
is_deleted | BOOLEAN | NOT NULL | FALSE |  
duration | INT | NOT NULL |   | 퀘스트 수행 기간



### 인덱스

1. (is_deleted, type)
    - 매일 정해진 시간 `is_deleted is FALSE and type = 'DAILY'`  인 퀘스트들을 전체 유저에게 발급.
    - 매주 정해진 시간 `is_deleted is FALSE and type = 'WEEKLY'`  인 퀘스트들을 전체 유저에게 발급.
    - 기습 퀴즈 이벤트 시 `is_deleted is FALSE and type = 'SURPRISE'`  인 퀘스트를 전체 유저에게 발급.

</details>

<details>
<summary><b>user_quest 테이블</b></summary>

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
user_id | BIGINT | NOT NULL |   | FK
quest_id | BIGINT | NOT NULL |   | FK
status | ENUM('IN_PROGRESS', 'COMPLETED', 'CLAIMED') | NOT NULL |   | 퀘스트 진행 상태
type | ENUM('NONE', 'DAILY', 'WEEKLY', 'SURPRISE') | NOT NULL |   | 퀘스트 유형
expires_at | TIMESTAMP | NOT NULL |   |  
is_expired | BOOLEAN | NOT NULL | FALSE |  
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |  

- 각 유저에게 발급된 퀘스트.
- 메인페이지의 퀘스트 목록, 기습퀴즈 이벤트 팝업을 통해 확인.

### 인덱스
1. (user_id, is_expired)
    - 메인페이지에서 유저에게 발급된 유효한 퀘스트를 조회.

</details>

# 분석/추천 도메인

## recommend_problem
<details>
<summary><b>recommended_problem_queue 테이블</b></summary>

사용자에게 제공할 AI 추천 문제 대기 테이블

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
user_id | BIGINT | NOT NULL |   | FK(user), 추천 대상 사용자 ID
problem_id | BIGINT | NOT NULL |   | FK(problem), 추천 대상 문제 ID
recommended_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 추천 시각
is_done | BOOLEAN | NOT NULL | FALSE | 해결 또는 기간 만료시 TRUE

- 사용자에 대해 문제가 1개 이하 남았을 때 AI API에 새로 5문제를 요청한다.
- 갱신 주기 (매일 새벽) 마다 각 활성 사용자에 대해 current_recommend_problem으로 한 문제를 내려준 뒤 모든 문제를 is_done=TRUE 처리하고 활성 이용자에 대해 5문제를 뽑아온다.

### 인덱스

1. (user_id, is_done)

</details>

<details>
<summary><b>recommended_problem 테이블</b></summary>

사용자에게 제공된 추천 문제

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK
user_id | BIGINT | NOT NULL, UNIQUE |   | FK
problem_id | BIGINT | NOT NULL |   | FK
updated_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |  

- 사용자가 문제를 해결 할 때마다 해당 사용자의 추천 문제인지를 확인하고 추천 문제가 맞다면 대기 테이블로 부터 새로 받아 update 한다.
- 갱신 주기 마다 대기 테이블의 문제로 update 한다.

### 인덱스

1. (user_id)

</details>

<details>
<summary><b>analysis_report 테이블</b></summary>

사용자에게 제공된 AI 분석 리포트

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 식별자
user_id | BIGINT | NOT NULL |   | FK(user), 회원 ID
content | JSON | NOT NULL |   | 리포트 본문
analyzed_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 분석 일시

</details>
