# 목차

- ### [회원 도메인]()
- ### [문제 도메인 (챗봇 / 커스텀)]()

<br>

# 회원 도메인

## **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자에게 개인 프로필, 학습 진행도, 분석 리포트 및 리그 정보 등을 제공하여 학습 동기를 강화하고 리텐션(재방문율)을 개선합니다.

  - **핵심 결과 (Key Result) 1:** 3분기 내 DAU/MAU 비율 30% 달성

- **문제 정의 (Problem):**

  - 사용자에게 학습 결과, 수준, 진척도에 대한 충분한 피드백을 제공하지 못하면 학습 동기가 떨어져 재방문률이 낮아집니다.

- **가설 (Hypothesis):** 학습 진행도, 분석 리포트, 리더보드 등을 제공하면 사용자에게 진행 상황 피드백이 제공되고 경쟁 요소와 보상 구조가 생기며 학습 지속률 및 재방문율이 향상될 것입니다.

- **관련 자료:**

  - [화면 설계서 및 기능 정의서](https://www.figma.com/design/TORr8kJXXyWTpxlLbII0hv/12-team-%EC%BD%94%EB%8F%85?node-id=7223-21707&p=f&t=AX8CNEJf2bDBt00v-0)

<br>

## **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용:**

- 타 사용자의 스탯 조회: 스트릭, 잔디, 해결한 문제 수, 누적 경험치 등 타 사용자의 스탯 조회 API는 개발하지 않습니다.

- 탈퇴 회원 영구 삭제: soft delete 방식으로 삭제한 회원 데이터에 대한 영구 삭제 정책은 포함하지 않습니다.

<br>

## **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 데이터베이스 스키마 (ERD)

[ERD Cloud](https://www.erdcloud.com/d/Nf7vn8YzZtsCQNvgZ)

- 회원 관련 주요 테이블 및 관계를 정의합니다.

- **주요 테이블 예시:**

  - `user`: 회원 정보 (회원ID, 아바타ID, 리그ID, 닉네임, 초기 레벨, 일일 목표 등)

  - `user_stats`: 회원 스탯 정보 (회원ID, 경험치, 해결한 문제 수, 도전 중인 문제 수, 스트릭 등)
  - `user_quest`: 퀘스트 진행 정보 (회원ID, 퀘스트ID, 진행 상태, 유효기간 등)
  - `analysis_report`: AI 분석 리포트 정보 (회원ID, 분석 결과 등)
  - `avatar`: 아바타 정보 (아바타ID, 이름, 이미지 주소 등)
  - `quest_template`: 퀘스트 정보 (퀘스트ID, 제목, 보상 등)

- **DDL (Data Definition Language):**

  ```sql

  ```

## API 명세

[API 명세 Google Sheet](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?gid=1899921009#gid=1899921009)

### 아바타 목록 조회 API

- **API 명세:**
  - `GET /api/avatars`
- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**

  - **처리 로직:**

    1. 아바타 전체 조회 (`avatar` 테이블)

    2. 아바타ID, 이미지가 저장된 주소 응답

<hr>

### 사용자 프로필 조회 API

- **API 명세:**
  - `GET /api/user/profile`
- **권한:**

  - 로그인한 사용자 (`IsAuthenticatedUser`)

- **구현 상세:**

  - **처리 로직:**

    1. 회원 ID로 회원의 프로필 응답 (`user`, `avatar` 테이블)

       1. 닉네임과 아바타 이미지가 저장된 주소 포함

<hr>

### 사용자 프로필 변경 API

- **API 명세:**

  - `PATCH /api/user/profile`

- **권한:**

  - 로그인한 사용자 (`IsAuthenticatedUser`)

- **구현 상세:**

  - **요청 (Request Body):** 닉네임, 아바타 ID

  - **처리 로직:**

    1. 요청 데이터 유효성 검증

       1. 닉네임: 길이(2 ~ 15), 금칙어 금지, 중복 금지, 특수문자 금지

    2. 회원 프로필 업데이트 (`user` 테이블)
    3. 변경된 닉네임, 아바타 주소 응답

<hr>

### 초기 설문 결과 저장 API

- **API 명세:**

  - `PATCH /api/user/init-survey`

- **권한:**

  - 로그인한 사용자 (`IsAuthenticatedUser`): 초기 설문 결과를 저장하지 않은 사용자만 저장 가능

- **구현 상세:**

  - **요청 (Request Body):** 초기 레벨, 일일 목표
  - **처리 로직:**

    1. 요청 데이터 유효성 검증

       1. 초기 레벨: `ENUM(”NEWBIE”, “PUPIL”, “SPECIALIST”)`

       2. 일일 목표: `ENUM(”ONE”, “THREE”, “FIVE”)`

    2. 회원 ID로 회원 정보 조회 (`user` 테이블)
    3. 회원 상태가 ‘초기 설문 미완료’로 초기 설문 결과 저장 가능 상태인지 검증 (초기 설문 결과 저장은 가입 시 단 한 번만 가능)
    4. 회원의 초기 레벨과 일일 목표 변경, 회원 상태를 ‘활성’으로 변경 (`user` 테이블)

<hr>

### 일일 목표 수정 API

- **API 명세:**

  - `PATCH /api/user/daily-goal`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**

  - **요청 (Request Body):** 일일 목표
  - **처리 로직:**

    1. 요청 데이터 유효성 검증

       1. 일일 목표: `ENUM(”ONE”, “THREE”, “FIVE”)`

    2. 회원 ID로 회원 정보 조회 (`user` 테이블)
    3. 회원의 일일 목표 변경 (`user` 테이블)

<hr>

### 회원 탈퇴 API

- **API 명세:**

  - `DELETE /api/user`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**

  - **처리 로직:**

    1. 회원 ID로 회원 정보 조회 (`user` 테이블)

    2. 회원의 회원 상태를 ‘탈퇴’로 변경 (`user` 테이블)
    3. 필요시 인증 토큰 무효화 및 소셜 로그인 해제 처리

<hr>

### 사용자 스탯 조회 API

- **API 명세:**

  - `GET /api/user/stats`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**

  - **처리 로직:**

    1. 회원 ID로 회원 스탯 정보 조회 (`user_stats` 테이블)

    2. 회원의 누적 경험치, 해결한 문제 수, 도전 중인 문제 수 응답

<hr>

### 사용자 퀘스트 조회 API

- **API 명세:**

  - `GET /api/user/quests`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**

  - **처리 로직:**

    1. 회원 ID로 유효기간이 지나지 않은 사용자 퀘스트 응답 (`user_quest`, `quest_template` 테이블)

       1. 퀘스트 정보, 퀘스트 진행 상태 포함

<hr>

### 퀘스트 보상 획득 API

- **API 명세:**

  - `POST /api/user/quests/{userQuestId}`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**

  **V1**

  - **처리 로직:**

    1. `userQuestId`로 퀘스트 진행 정보 조회 (`user_quest` 테이블)

    2. 퀘스트 진행 상태가 ‘퀘스트 완료’이며 유효기간이 지나지 않은 등 보상 획득 가능 상태인지 검증
    3. 퀘스트 진행 상태를 ‘보상 획득 완료’로 변경 (`user_quest` 테이블)
    4. 회원의 누적 경험치 업데이트 (`user_stats` 테이블)
    5. 회원의 리더보드 주간 경험치 업데이트 (`leaderboard` 테이블)

  - **트랜잭션 관리:** 퀘스트 진행 상태 변경, 누적 경험치 업데이트, 주간 경험치 업데이트가 모두 성공해야 함

  - **동시성 처리**: 클라이언트가 동일 요청을 여러 번 보낼 시 중복 획득 방지해야 함

  - **권한 검증**: 요청한 사용자가 `userQuestId`의 소유자인지 확인해야 함

  ***

  **V2**

  - 주간 경험치 업데이트를 Redis에서 진행

<hr>

### 사용자 스트릭 조회 API

- **API 명세:**

  - `GET /api/user/streak`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**

  - **처리 로직:**

    1. 회원 ID로 회원 스탯 정보 조회 (`user_stats` 테이블)

    2. 회원의 스트릭 응답

<hr>

### 잔디 조회 API

- **API 명세:**

  - `GET /api/user/contribution`
  - 쿼리 파라미터: `from_date`, `to_date` (기간 필터)

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**

  - **처리 로직:**

    1. 쿼리 파라미터 유효성 검증:

       1. `from_date`, `to_date`: 기간은 최대 1년으로 제한

    2. 회원 ID로 회원 스탯 정보 조회 (`user_stats` 테이블)
    3. 입력 받은 기간 내 날짜와 해당 날짜의 문제 해결 수 목록을 응답

<hr>

### 분석 리포트 조회 API

- **API 명세:**

  - `GET /api/user/report`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**

  - **처리 로직:**

    1. 회원 ID로 회원의 분석 리포트 조회 (`analysis_report` 테이블)

    2. 분석 기간과 분석 결과를 포함하여 응답

<hr>

### 사용자 소속 리그 조회 API

- **API 명세:**

  - `GET /api/user/league`

- **권한:**
  - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**

  - **처리 로직:**

    1. 회원 ID로 회원이 속한 리그 정보를 응답 (`user`, `league` 테이블)

       1. 리그 이름, 리그의 로고 이미지가 저장된 주소 포함

## **기술 스택 (Technology Stack)**

- **Backend:** Java / Spring Boot
- **Database:** MySQL

- **Cache:** Redis (리더보드 실시간 랭킹)

<br>

## **이외 고려사항들 (Other Considerations)**

- **데이터 정합성:**

  - 퀘스트 보상 획득에 따른 퀘스트 진행 상태, 누적 경험치, 주간 경험치 업데이트가 누락 되지 않도록 트랜잭션 처리 필요.

<br>

## **함께 논의하고 싶은 내용 (Open Questions)**

- **AI 분석 레포트 생성 정책:**

  - 매주 모든 사용자에게 분석 레포트를 생성해줄 것인지, AI 서버의 부하를 줄이기 위해 일정 조건을 만족한 사용자만 생성해줄 것인지에 대한 정책 수립 필요

- **AI 분석 레포트 생성 비동기 처리:**

  - 모든 사용자의 분석 레포트를 동기 방식으로 처리하면 매우 긴 시간 동안 스레드가 낭비됨. AI 서버로의 분석 레포트 생성은 메시지 큐를 이용한 비동기 처리, AI 서버로부터의 결과 반환은 웹훅을 이용하는 방식에 대한 논의 필요

  - AI 서버의 처리 실패 또는 웹훅 수신 실패 시 재시도 및 fallback 정책 결정 필요
  - 분석 레포트 생성 성공 시 사용자에게 알림 발송 고려

<br>

## **용어 정의 (Glossary)**

- **회원 상태 (User Status)**

  - `ACTIVE`: 활성

  - `ONBOARDING`: 초기 설문 미완료
  - `DORMANT`: 휴면
  - `DELETED`: 탈퇴

- **퀘스트 진행 상태 (Quest Progress Status)**

  - `IN_PROGRESS`: 퀘스트 진행 중

  - `COMPLETED`: 퀘스트 완료
  - `CLAIMED`: 보상 획득 완료
