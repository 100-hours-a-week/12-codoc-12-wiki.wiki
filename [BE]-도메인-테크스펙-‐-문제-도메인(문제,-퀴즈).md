# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자에게 코딩테스트 준비에 유의미한 도움이 되는 컨텐츠를 제공하고 학습 히스토리의 관리, 가공을 통해 올바른 학습 방향을 제시한다.
- **문제 정의 (Problem):**
    - 사용자의 상태에 대한 고려 없이 단순한 문제의 제공이 반복되면 사용자의 학습 효율성과 동기가 떨어진다.
- **가설 (Hypothesis):** 기존의 코딩테스트 학습 플랫폼들 관는 차별화된 독해 컨텐츠를 제공하고 사용자의 학습 상태를 트래킹하며 역량 강화에 도움을 줄 수 있는 문제를 지속적으로 추천하면 학습 지속률과 서비스 사용 경험이 향상될 것이다.
- **관련 자료:**
    - [[화면 설계서 및 기능 정의서](https://github.com/100-hours-a-week/12-codoc-12-wiki/wiki/%5BBE%5D-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99-%E2%80%90-%EB%AC%B8%EC%A0%9C-%EB%8F%84%EB%A9%94%EC%9D%B8%28%EB%AC%B8%EC%A0%9C%2C-%ED%80%B4%EC%A6%88%29/%5B%3Chttps://www.figma.com/design/TORr8kJXXyWTpxlLbII0hv/12-team-%EC%BD%94%EB%8F%85?node-id=7223-21707&p=f&t=gRdwAUPtAZQq0abD-0%3E%5D(%3Chttps://www.figma.com/design/TORr8kJXXyWTpxlLbII0hv/12-team-%EC%BD%94%EB%8F%85?node-id=7223-21707&p=f&t=gRdwAUPtAZQq0abD-0%3E))]([https://www.figma.com/design/TORr8kJXXyWTpxlLbII0hv/12-team-코독?node-id=7223-21707&p=f&t=gRdwAUPtAZQq0abD-0](https://www.figma.com/design/TORr8kJXXyWTpxlLbII0hv/12-team-%EC%BD%94%EB%8F%85?node-id=7223-21707&p=f&t=gRdwAUPtAZQq0abD-0))

# **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용:**

- **코딩테스트 문제 해결 코드 작성 및 채점 :** 코드 작성과 채점을 제공하는 기존 수많은 플랫폼들이 존재하며 CODOC(코독)은 모바일 환경에서 사용하는 것을 권장하기 때문에 IDE를 이용하는 것은 부적절합니다. 기존 플랫폼들이 집중한 구현/디버깅 능력 대신 독해, 문제 유형 파악 능력을 기르는 것이 서비스의 핵심 가치입니다.
# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **데이터베이스 스키마 (ERD)**

https://www.erdcloud.com/d/Nf7vn8YzZtsCQNvgZ

- 문 관련 주요 테이블 및 관계를 정의합니다.
- **주요 테이블:**
    - `problem` : 문제 정보 (문제 ID, 제목, 내용, 레벨(난이도), AI 제공 answer_guide)
    - `problem algorithm tag` : 문제 - 알고리즘 태그 쌍 (문제 ID, 알고리즘 태그 ID)
    - `summary_card` : 문제 요약 카드 정보 (요약 카드 ID, 문제 ID, 선지 정보, 정답 정보 )
    - `summary_card_submit_history` : 문제 요약 카드 제출 기록 (제출 기록 ID, 회원 ID, 요약 카드 ID, 문단 유형 ID, 제출 결)
    - `quiz` : 문제 퀴즈 정보 (퀴즈 ID, 문제 ID, 퀴즈 태그 ID, 질문 정보, 선지 정보, 정답 정보, 퀴즈 순서)
    - `quiz_submit_history`  : 문제 퀴즈 제출 기록 (제출 기록 ID, 회원 ID, 퀴즈 ID, 제출 결과)
    - `problem_view_history` : 문제 조회 기록 (조회 기록 ID, 회원 ID, 문제 ID)
    - `problem_solving_status` : 문제 해결 상태 기록 (문제 해결 상태 ID, 회원 ID, 문제 ID, 해결 진행 상태(NOT_ATTEMPTED, IN_PROGRESS, SUMMARY_PASSED, SOLVED))
    - `problem_submit_history` : 문제 도전 기록 (문제 도전 기록 ID, 회원 ID, 문제 ID, 제출 결과)
    - `recommended_problem` : AI 문제 추천 정보 (추천 ID, 회원 ID, 문제 ID, 해결 여부)
    - `popular_problem` : 인기 문제 추천 정보 (추천 ID, 문제 ID, 조회수, 집계 시작 시간, 집계 마감 시간)
        - 추후 redis에 저장하는 것으로 개선.
    - `user_quest`  : 퀘스트 진행 상태 (퀘스트 진행 상태 ID, 회원 ID, 퀘스트 ID, 진행 상태, 유효 기간)
    - `leaderboard`  : 리더보드 (리더보드 ID, 회원 ID, 소속 그룹 ID, 주간 획득 경험치 )

## **API 명세 (API Specifications)**

- **목차:**
    - 문제 목록 조회 API
    - 문제 검색 API
    - 문제 상세 조회 API
    - 문제 북마크 등록 API
    - 문제 북마크 해제 API
    - 인기 문제 조회 API
    - AI 추천 문제 조회 API
    - 문제 요약 카드 제출 API
    - 퀴즈 채점 API
    - 문제 결과 제출 API
    - 코독이 기습 퀴즈 문제 조회 API
    - 코독이 기습 퀴즈 제출 API

---

### 문제 목록 조회 API - v1

- **API 명세:**
    - `GET`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A105:A110)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A105:A110)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **요청 (Request Body):**
    
    필터 정보 (레벨, 알고리즘 태그, 본인 풀이 상태, 북마크 여부), 페이지네이션 정보 (cursor, limit)
    
    - **처리 로직:**
        1. 요청 데이터 유효성 검증 (필터 조건, 페이지네이션)
        2. `bookmark, problem_solving_status, problem algorithm tag, problem`  테이블 조회를 통해 필터에 맞는 문제 목록을 제공.
            - 필터링 우선순위 : 북마크, 문제 해결 상태, 알고리즘 태그, 레벨
        3. `problem_view_history` 테이블에 유저의 조회 정보를 업데이트.

### 문제 검색 API - v2

- **API 명세:**
    - `GET /search`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A111:A117)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A111:A117)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **요청 (Request Body):**
    
    필터 정보 (레벨, 알고리즘 태그, 본인 풀이 상태, 북마크 여부), 페이지네이션 정보 (cursor, limit), 검색어
    
    - **처리 로직:**
        1. 요청 데이터 유효성 검증 (필터 조건, 페이지네이션)
        2. `bookmark, problem_solving_status, problem algorithm tag, problem`  테이블 조회를 통해 필터에 맞는 문제 목록을 제공.
            - 필터링 우선순위 : 북마크, 문제 해결 상태, 알고리즘 태그, 레벨, 검색어

### 문제 상세 조회 API - v1, v2

- **API 명세:**
    - `GET /{problemId}`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A116:A120)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A116:A120)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **처리 로직:**
        1. 요청 데이터 유효성 검증 (문제 ID).
        2. `problem` 테이블 조회 이후 문제 데이터 제공.
            1. 문제 정보 제공 시 answer_guide 정보는 제공하지 않도록 주의
        3. `problem algorithm tag,bookmark, problem_solving_status` 등의 테이블을 통해 문제에 대한 추가 정보 
        4. `summary_card` , `quiz` 테이블에서 문제ID를 조회, 문제에 해당하는 요약카드, 퀴즈 정보를 미리 제공.
            1. 요약 카드, 퀴즈 정보 제공 시 정답 정보는 제공하지 않도록 주의
        5. `problem_solving_status` 에 진행상태가 저장되어 있지 않다면 `IN_PROGRSS` 로 삽입.
- **v2 추가 사항:**
    - 실시간 인기 문제 선정을 위해 데이터 수집, 동시성 처리
        - `problem_view_history` 테이블에 유저의 조회 정보를 업데이트.
        - 1시간 마다 `problem_view_history` 테이블의 최근 1시간 정보를 통해 가장 많이 조회된 문제를 인기 문제로 선정, `popular_problem` 테이블에 추가.

### 문제 북마크 등록 API - v1

- **API 명세:**
    - `PUT /{problemId}/bookmark`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A121:A125)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A121:A125)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **처리 로직:**
        1. 요청 데이터 유효성 검증 (문제 ID).
        2. `bookmark` 테이블에 `(user_id, problem_id)` 쌍이 없다면 추가.

### 문제 북마크 해제 API - v1

- **API 명세:**
    - `DELETE /{problemId}/bookmark`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A128:A132)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A128:A132)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **처리 로직:**
        1. 요청 데이터 유효성 검증 (문제 ID).
        2. `bookmark` 테이블에 `(user_id, problem_id)` 쌍이 있다면 삭제.

### 인기 문제 조회 API - v2

- **API 명세:**
    - `GET /trending`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A131:A134)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A131:A134)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **처리 로직:**
        1. `popular_problem` 테이블을 조회해서 가장 최근 추가된 `problem_id` 를 제공.
        2. 테이블이 비어 있다면 `404 POPULAR_PROBLEM_NOT_FOUND` 

### AI 추천 문제 조회 API  - v2

- **API 명세:**
    - `GET /recommended`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A135:A138)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A135:A138)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **처리 로직:**
        1. 사용자에게 발급된 추천 문제 중 아직 해결되지 않은 문제를 하나 조회해서 제공.
        2. `recommended_problem`  테이블에서 (`user_id`, `is_done`) 인덱스를 통해 `limit=1` 로 추천문제를 하나 뽑아 올 수 있음.
        문제 요약 카드 제출 API - v1
- **API 명세:**
    - `POST /{problemId}/summary/submit`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A160:A166)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A160:A166)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **요청 (Request Body):**
        
        문제 요약 카드의 각 선택지에 대해 선택한 정답 번호. 
        
    - **처리 로직:**
        1. 요청 데이터 유효성 검증 (문제 ID).
        2. 답변 형식 적합성 검증 (정답 개수(default : 4), 정답 범위 )
        3. `summary_card` 테이블에서 회원이 제출한 요약 카드의 문제 번호에 해당하는 요약 카드 데이터를 찾아 채점을 진행.
        4. 각 문단에 대해 문단 유형, 제출 결과를 `summary_card_submit_history` 테이블에 저장.
        5. 모든 문답에 대해 정답을 맞았고 `problem_solving_status` 테이블 에서 해당 문제에 대한 `status` 가 `IN_PROGRESS` 인 경우 `status` 를 `SUMMARY_PASSED` 로 변경. 
        6. 채점 결과 (각 문단에 대한 회원의 답안의 정답 여부)를 반환.

### 문제 요약 카드 제출 API - v1

- **API 명세:**
    - `POST /{problemId}/summary/submit`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A160:A166)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A160:A166)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **요청 (Request Body):**
        
        문제 요약 카드의 각 선택지에 대해 선택한 정답 번호. 
        
    - **처리 로직:**
        1. 요청 데이터 유효성 검증 (문제 ID).
        2. 답변 형식 적합성 검증 (정답 개수(default : 4), 정답 범위 )
        3. `summary_card` 테이블에서 회원이 제출한 요약 카드의 문제 번호에 해당하는 요약 카드 데이터를 찾아 채점을 진행.
        4. 각 문단에 대해 문단 유형, 제출 결과를 `summary_card_submit_history` 테이블에 저장.
        5. 모든 문답에 대해 정답을 맞았고 `problem_solving_status` 테이블 에서 해당 문제에 대한 `status` 가 `IN_PROGRESS` 인 경우 `status` 를 `SUMMARY_PASSED` 로 변경. 
        6. 채점 결과 (각 문단에 대한 회원의 답안의 정답 여부)를 반환.

### 퀴즈 채점 API - v1

- **API 명세:**
    - `POST /{problemId}/quizzes/{quizId}/grade`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?gid=1899921009#gid=1899921009&range=A167:A173)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?gid=1899921009#gid=1899921009&range=A167:A173)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **요청 (Request Body):**
        
        퀴즈 문제에 대해 선택한 정답 번호
        
    - **처리 로직:**
        1. 요청 데이터 유효성 검증 (문제 ID, 퀴즈 ID).
        2. 답변 형식 적합성 검증 (정답 범위 )
        3. `quiz` 테이블에서 회권이 제출한 퀴즈 ID 에 해당 하는 퀴즈 데이터를 찾아 채점을 진행.
        4. 채점 결과를 `quiz_submit_history` 테이블에 저장.
        5. 채점 결과 (회원의 답안의 정답 여부)를 반환.

### 문제 결과 제출 API - v1, v2, v3

- **API 명세:**
    - `POST /api/problems/{problemId}/submit`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?gid=1899921009#gid=1899921009&range=A174:A178)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?gid=1899921009#gid=1899921009&range=A174:A178)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **요청 (Request Body):**
        
        퀴즈 문제에 대해 선택한 정답 번호
        
    - **처리 로직:**
        1. 요청 데이터 유효성 검증 (문제 ID).
        2. `quiz_submit_history` 의 기록을 바탕으로 회원이 해당 문제의 퀴즈에서 맞은 개수를 확인.
        3. `problem_submit_history` 에 결과를 기록.
        4. `problem_solving_status` 에서 `SUMMARY_PASSED` 상태이며 퀴즈를 모두 맞았다면 `SOLVED` 로 상태 변경.
            - `user` 의 도전 중인 문제 수 1 감소, 해결한 문제 수 1 증가, 누적 경험치 증가.
            - `daily_solve_count` 의 당일 문제 해결 수 1 증가.
            - 리그 시즌이 진행 중이라면 `leadederboard` 의 주간 획득 경험치 증가. (v2)
            - `recommended_problem` 을 조회 (`is_done = false`), 가장 먼저 조회되는 문제라면 AI 추천 문제 해결 보너스 경험치 획득. `is_done = true` 로 변경, `is_done = false` 인 추천 문제 수가 2이하라면 문제 추천 AI에게 새로운 추천 문제 5개를 요청해서 추가. (v2)
        5. `user_quest` 에 유저에게 발급되어 있는 활성 퀘스트들의 조건을 재확인하고 `status` 를 업데이트.
        6. 채점 결과 (전체 정답 여부, 맞은 수, 경험치 증가 여부) 를 반환.
- **v3 추가 사항:**
    - **리더보드 redis로 이관.**

### 코독이 기습 퀴즈 문제 조회 API - v3

- **API 명세:  // 추가 예정**
    - `GET`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?gid=1899921009#gid=1899921009&range=A174:A178)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?gid=1899921009#gid=1899921009&range=A174:A178)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **처리 로직:**
        1. 요청 데이터 유효성 검증 (기습 퀴즈 ID).
        2. 기습 퀴즈 데이터 제공.

### 코독이 기습 퀴즈 제출 API - v3

- **API 명세:  // 추가 예정**
    - `POST`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?gid=1899921009#gid=1899921009&range=A174:A178)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?gid=1899921009#gid=1899921009&range=A174:A178)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **요청 (Request Body):**
    - **처리 로직:**
        1. 기습 퀴즈 정답 데이터를 바탕으로 회원의 제출을 채점.
        2. 정답이 맞았다면 회원의 순위를 기습퀴즈 리더보드에 반영. (제출 시간 순)
        3. 회원의 정답 여부를 반환.