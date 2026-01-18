# **배경 (Background)**

- **프로젝트 목표 (Objective):**
  - 사용자가 학습의 질을 높일 수 있도록 AI 챗봇 기능을 제공한다.

  - 사용자가 외부 알고리즘 문제를 간편하게 학습할 수 있도록 커스텀 문제 생성 기능을 제공한다.

- **문제 정의 (Problem):**
  - AI 기능은 응답 속도가 느리므로 이를 개선하지 않으면 사용자 경험에 악영향을 끼칠 수 있다.

- **가설 (Hypothesis):** AI 기능을 통해 사용자 경험과 리텐션을 개선한다.

- **관련 자료:**
  - [화면 설계서 및 기능 정의서](https://www.figma.com/design/TORr8kJXXyWTpxlLbII0hv/12-team-코독?node-id=7223-21707&p=f&t=gRdwAUPtAZQq0abD-0)

<br>

# **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용:**

- AI 챗봇 및 커스텀 문제 생성 로직

<br>

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 데이터베이스 스키마 (ERD)

[ERD Cloud](https://www.erdcloud.com/d/Nf7vn8YzZtsCQNvgZ)

- 챗봇 및 커스텀 문제 관련 주요 테이블 및 관계를 정의합니다.

- **주요 테이블 예시:**
  - `chatbot_message_history`: 챗봇 대화 기록 (대화 ID, 세션 ID, 사용자 메시지, AI 메시지 등)

  - `custom_problem`: 커스텀 문제 (커스텀 문제 ID, 회원 ID, 제목, 내용 등)
  - `custom_quiz`: 커스텀 퀴즈 (커스텀 퀴즈 ID, 커스텀 문제 ID, 질문, 선지 등)
  - `custom_summary_card`: 커스텀 요약 카드 (커스텀 요약 카드 ID, 커스텀 문제 ID, 선지 등)

<br>

## API 명세

[API 명세 Google Sheet](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?gid=1899921009#gid=1899921009)

- 목차:
  - [챗봇 메시지 전송 API](https://www.notion.so/2e9433902b6380768607f92e05c87a7d?pvs=21)

  - [챗봇 메시지 목록 조회 API](https://www.notion.so/2e9433902b6380768607f92e05c87a7d?pvs=21)
  - [챗봇 메시지 중단 API](https://www.notion.so/2e9433902b6380768607f92e05c87a7d?pvs=21)
  - [커스텀 문제 목록 조회 API](https://www.notion.so/2e9433902b6380768607f92e05c87a7d?pvs=21)
  - [커스텀 문제 상세 조회 API](https://www.notion.so/2e9433902b6380768607f92e05c87a7d?pvs=21)
  - [커스텀 문제 생성 API](https://www.notion.so/2e9433902b6380768607f92e05c87a7d?pvs=21)
  - [커스텀 문제 삭제 API](https://www.notion.so/2e9433902b6380768607f92e05c87a7d?pvs=21)

---

### 챗봇 메시지 전송 API

- **API 명세:**
  - `POST /api/chatbot/messages`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - **요청 (Request Body):** 문제 ID(`problemId`), 사용자 메시지 내용

  - **처리 로직:**
    1. 인증 확인:
       1. 인증 필터에서 요청 헤더에 담긴 Access Token을 검증한다.
          1. JWT 서명 및 만료 여부 등을 확인한다.

       2. 유효하면 Security Context에 식별자 `userId`를 저장한다.

    2. 요청 데이터 유효성 검증:
       1. 사용자 메시지 내용: 글자수(최대 500자)를 확인한다.
    3. 문제 ID로 문제의 존재 여부를 확인한다.
       1. 문제가 존재하지 않으면 404를 응답한다.
    4. `userId`와 `problemId`를 기준으로 Redis에서 챗봇 세션을 조회한다.
       1. 세션이 존재하지 않으면 404를 응답한다.
    5. 챗봇 대화 기록을 생성한다. (`chatbot_message_history` 테이블)
       1. 사용자 메시지 내용 저장
    6. 문제 ID로 문제의 정답 가이드를 조회한다. (`problem` 테이블)
    7. AI 서버에 챗봇의 답변 생성을 요청한다.
       1. 대화 기록 ID, 회원 ID, 문제 ID, 세션 ID, 현재 문단 노드, 메시지 내용, 답변 가이드 포함
    8. AI 서버로부터 생성된 챗봇 답변을 응답 받아 챗봇 대화 기록을 업데이트한다. (`chatbot_message_history` 테이블)
       1. 대화 기록 ID로 대화 기록 조회 후 챗봇 메시지, 정답 여부 업데이트
    9. 챗봇의 답변 생성 결과를 응답한다.
       1. 대화 기록 ID, 챗봇 메시지 포함

<hr>

### 챗봇 대화 기록 조회 API

- **API 명세:**
  - `GET /api/problems/{problemId}/chatbot/messages`

  - 쿼리 파라미터: `cursor`, `limit` (페이지네이션)

  - 페이지네이션: Cursor 기반 페이지네이션 (정렬: `created_at DESC, id DESC`)

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`): 자신의 대화 기록만 조회 가능

- **구현 상세:**
  - **처리 로직:**
    1. 인증 확인:
       1. 인증 필터에서 요청 헤더에 담긴 Access Token을 검증한다.
          1. JWT 서명 및 만료 여부 등을 확인한다.

       2. 유효하면 Security Context에 식별자 `userId`를 저장한다.

    2. 파라미터 검증:
       1. Spring Validation을 활용한다.

       2. `cursor`: `{created_at: datetime, id: bigint}` 형식
       3. `limit`: 숫자 (최대 50, 기본값 20)

    3. `problemId`로 문제의 존재 여부를 확인한다.
       1. 존재하지 않으면 404를 응답한다.
    4. `userId`와 `problemId`를 기준으로 Redis에서 챗봇 세션을 조회한다.
       1. 세션이 존재하지 않으면 빈 배열을 응답한다.
    5. 세션 ID를 기준으로 챗봇 대화 기록을 조회한다. (`chatbot_message_history` 테이블)
       1. 페이지네이션을 적용한다.

       ```sql
       WHERE created_at < :created_at OR (created_at = :created_at AND id < :id)
       ORDER BY created_at DESC, id DESC
       LIMIT :limit;
       ```

    6. 조회한 데이터를 응답한다.
       1. 대화 기록 ID, 사용자 메시지 내용, 챗봇 메시지 내용, 문단 노드 등을 포함한다.

       2. 다음 페이지 조회를 위한 `nextCursor`를 포함한다. `nextCursor`는 응답 목록의 마지막 요소 기준으로 생성된다. 다음 페이지가 없을 경우 `nextCursor`는 `null`로 응답한다.

  - **인덱스**: 조회 성능을 높이기 위해 `chatbot_message_history` 테이블에 인덱스를 설정한다.
    - (`created_at`, `id`)

<hr>

### 챗봇 메시지 중단 API

- **API 명세:**
  - `DELETE /api/chatbot/messages`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`): 자신의 대화만 중단 가능
- **구현 상세:**
  - **요청 (Request Body):** 대화 기록 ID

  - **처리 로직:**
    1. 인증 확인:
       1. 인증 필터에서 요청 헤더에 담긴 Access Token을 검증한다.
          1. JWT 서명 및 만료 여부 등을 확인한다.

       2. 유효하면 Security Context에 식별자 `userId`를 저장한다.

    2. 권한 검증: `userId` 및 대화 기록 ID를 기준으로 요청한 사용자가 대화 기록의 소유자인지 확인한다. (`chatbot_message_history` 테이블)
    3. AI 서버에 챗봇의 답변 생성 중단을 요청한다.
    4. 대화 기록 ID를 기준으로 챗봇 대화 기록을 삭제한다. (`chatbot_message_history` 테이블)

<hr>

### 커스텀 문제 목록 조회 API

- **API 명세:**
  - `GET /api/user/custom-problems`

  - 쿼리 파라미터: `cursor`, `limit` (페이지네이션)
  - 페이지네이션: Cursor 기반 페이지네이션 (정렬: `created_at DESC, id DESC`)

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`): 자신이 생성한 문제 목록만 조회 가능
- **구현 상세:**
  - **처리 로직:**
    1. 인증 확인:
       1. 인증 필터에서 요청 헤더에 담긴 Access Token을 검증한다.
          1. JWT 서명 및 만료 여부 등을 확인한다.

       2. 유효하면 Security Context에 식별자 `userId`를 저장한다.

    2. 파라미터 검증:
       1. Spring Validation을 활용한다.

       2. `cursor`: `{created_at: datetime, id: bigint}` 형식
       3. `limit`: 숫자 (최대 50, 기본값 20)
       4. `problemId`: PathVariable 숫자

    3. `userId`를 기준으로 커스텀 문제 목록을 조회한다. (`custom_problem` 테이블)
       1. 페이지네이션을 적용한다.

       ```sql
       WHERE created_at < :created_at OR (created_at = :created_at AND id < :id)
       ORDER BY created_at DESC, id DESC
       LIMIT :limit;
       ```

    4. 조회한 데이터를 응답한다.
       1. 커스텀 문제 ID, 제목, 생성일 등을 포함한다.

       2. 다음 페이지 조회를 위한 `nextCursor`를 포함한다. `nextCursor`는 응답 목록의 마지막 요소 기준으로 생성된다. 다음 페이지가 없을 경우 `nextCursor`는 `null`로 응답한다.

  - **인덱스**: 조회 성능을 높이기 위해 `custom_problem` 테이블에 인덱스를 설정한다.
    - (`user_id`, `created_at`, `id`)

<hr>

### 커스텀 문제 상세 조회 API

- **API 명세:**
  - `GET /api/custom-problems/{customProblemId}`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`): 자신이 생성한 문제만 조회 가능
- **구현 상세:**
  - **처리 로직:**
    1. 인증 확인:
       1. 인증 필터에서 요청 헤더에 담긴 Access Token을 검증한다.
          1. JWT 서명 및 만료 여부 등을 확인한다.

       2. 유효하면 Security Context에 식별자 `userId`를 저장한다.

    2. `customProblemId`를 기준으로 커스텀 문제를 조회한다.(`custom_problem` 테이블)
       1. 존재하지 않으면 404를 응답한다.

    3. 권한 검증: `userId` 및 조회한 커스텀 문제를 기준으로 요청한 사용자가 해당 커스텀 문제의 소유자인지 확인한다.
    4. `customProblemId`를 기준으로 커스텀 퀴즈와 요약 카드를 조회한다.
       1. (`custom_quiz`, `custom_summary_card` 테이블)

    5. 조회한 데이터를 응답한다.
       1. 커스텀 문제 ID, 제목, 본문, 퀴즈 질문, 퀴즈 선지, 요약 카드 선지 등을 포함한다.

<hr>

### 커스텀 문제 생성 API

- **API 명세:**
  - `POST /api/custom-problems`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - **요청 (Request Body)**: S3에 저장된 파일 키
  - **처리 로직:**
    1. 인증 확인:
       1. 인증 필터에서 요청 헤더에 담긴 Access Token을 검증한다.
          1. JWT 서명 및 만료 여부 등을 확인한다.

       2. 유효하면 Security Context에 식별자 `userId`를 저장한다.

    2. 요청 데이터 유효성 검증:
       1. S3 파일 키: S3 HEAD 요청을 통해 해당 데이터가 버킷에 있고, 접근 가능한지 확인한다.
    3. AI 서버에 문제 생성을 요청한다.
       1. `userId`, S3 파일 키를 포함한다.
    4. AI 서버로부터 생성된 문제를 응답 받아 DB에 저장한다. (`custom_problem`, `custom_quiz`, `custom_summary_card` 테이블)
    5. 생성된 커스텀 문제의 정보를 응답한다.
       1. 커스텀 문제 ID, 제목, 생성일 등을 포함한다.

<hr>

### 커스텀 문제 삭제 API

- **API 명세:**
  - `DELETE /api/custom-problems/{customProblemId}`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`): 자신이 생성한 문제만 삭제 가능
- **구현 상세:**
  - **처리 로직:**
    1. 인증 확인:
       1. 인증 필터에서 요청 헤더에 담긴 Access Token을 검증한다.
          1. JWT 서명 및 만료 여부 등을 확인한다.

       2. 유효하면 Security Context에 식별자 `userId`를 저장한다.

    2. `customProblemId`를 기준으로 커스텀 문제를 조회한다.(`custom_problem` 테이블)
       1. 존재하지 않으면 404를 응답한다.
    3. 권한 검증: `userId` 및 조회한 커스텀 문제를 기준으로 요청한 사용자가 해당 커스텀 문제의 소유자인지 확인한다.
    4. `customProblemId`를 기준으로 커스텀 퀴즈와 요약 카드를 조회한다.
       1. (`custom_quiz`, `custom_summary_card` 테이블)
    5. 해당 커스텀 문제, 퀴즈, 요약 카드 모두 soft delete 처리한다.

  - **트랜잭션 관리:** 삭제하려는 커스텀 문제에 포함된 커스텀 퀴즈와 커스텀 요약 카드 삭제가 모두 성공해야 한다.
  - **soft delete:** 이후 삭제된 커스텀 문제 조회 요청 시 404를 응답해야 한다.

<br>

## **기술 스택 (Technology Stack)**

- **Backend:** Java / Spring Boot

- **Database:** MySQL
- **Cache:** Redis (챗봇 세션 관리)
- **Infrastructure:** AWS (S3)

<br>

# **함께 논의하고 싶은 내용 (Open Questions)**

- **커스텀 문제 생성 / AI 챗봇 답변 생성 비동기 처리:**
  - AI 서버에서 커스텀 문제를 생성하거나 챗봇 답변을 생성하는 데 오래 걸릴 경우 동기 방식은 스레드를 장시간 점유하고 사용자 경험을 해칠 수 있다.
- **커스텀 문제 생성 Rate Limit:**
  - AI 서버에서 하나의 문제를 생성하는 데 필요한 리소스가 크므로 사용자당 요청 가능 횟수를 제한할 필요가 있다.

<br>

# **용어 정의 (Glossary)**

- **문단**:
  - 모든 문제는 아래 네 개의 문단으로 구분된다.

  - `BACKGROUND`: 문제의 배경
  - `GOAL`: 문제의 목표
  - `RULE`: 문제의 규칙
  - `CONSTRAINT`: 문제의 제약사항

- **문단 노드**: 문제의 네 문단 중 현재 챗봇과 대화에서 다루고 있는 문단
