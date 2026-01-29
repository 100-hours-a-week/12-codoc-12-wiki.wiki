# ERD

### [ERD Cloud](https://www.erdcloud.com/d/Nf7vn8YzZtsCQNvgZ)

# 공통

### ENUM 타입을 사용하지 않는 이유

- ENUM 타입은 DBMS 마다 호환이 되지 않기 때문에 마이그레이션에 어려움이 있습니다.
- 애플리케이션 레벨에서도 enum을 사용하면 데이터를 중복해서 관리(추가, 수정, 삭제)해야 하기 때문에 애플리케이션 레벨에서만 관리하는 게 더 편리하다고 판단했습니다.

### PK를 BIGINT, AUTO_INCREMENT 로 통일한 이유

- 32비트 INT 타입은 약 21억 (UNSIGNED의 경우 42억) 을 넘어가면 데이터를 추가 할 수 없기 때문에 미리 타입을 넉넉하게 잡았습니다.
- 공간을 모두 활용하면서 id를 구분하기 위해서 AUTO_INCREMENT를 사용했습니다.

# 회원 도메인

<h2>user 테이블</h2>

<p>사용자 정보 저장 테이블</p>

| 이름        | 타입        | 제약조건 | 기본값            | 설명                                                                                                                                                                       |
| ----------- | ----------- | -------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id          | BIGINT      | NOT NULL |                   | PK, 유저 식별 번호           |                                                                                                                                        
| nickname    | VARCHAR(15) | NOT NULL |                   | 닉네임                     |                                                                                                                                          |
| league_id   | INT      | NULL |                   | FK(league) 소속 리그                                                                                                                                                                                                                                                                                                 |
| avatar_id   | INT      | NULL     |                   | FK(avatar) 사용중인 프로필 아바타                                                                                                                                          |
| init_level  | VARCHAR(20) | NULL |                   | 초기 설문 결과로 설정된 초기 사용자 실력 수준. 문제 풀이 데이터가 없는 사용자의 초기 상태에서 문제 추천을 위해 사용. ENUM("NEWBIE", "PUPIL", "SPECIALIST") |
| daily_goal  | VARCHAR(20) | NULL |                   | 일일 문제 해결 목표. ENUM("ONE", "THREE", "FIVE")                                                                                                                                     |
| status  | VARCHAR(20)     | NOT NULL |             | 회원 상태. ENUM("ACTIVE", "ONBOARDING", "DORMANT", "DELETED")                                                                                                                                                                |
| last_access | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 최종 접속 시간                                                                                                                                                             |
| created_at  | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                                                                                                                                                                  |
| updated_at  | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 최근갱신 시간                                                                                                                                                              |
| deleted_at  | TIMESTAMP   | NULL     |                   | 탈퇴 일시                                                                                                                                                                  |

### solved_cnt, solving_cnt, league_id 반정규화

- 메인페이지, 마이페이지 상에서 자주 조회되는 정보의 반정규화를 해 DB 접근 수를 감축
- league_id 의 경우 새로 회원가입한 유저는 리더보드 테이블에 정보가 존재하지 않기 때문에 user 테이블에서 관리.

### 인덱스

1. (is_deleted, last_access, league_id)
   - 전체 활성 유저 조회.
   - 활성 기준은 `is_deleted != FALSE and last_access + activate_thresold ≥ CURRENT_TIME`
   - `acitivate_threshold` 는 1MONTH 로 설정하고 추후 조절 예정
   - 퀘스트 발급, AI 추천 문제 발급, 리더보드 그룹 배정 등 주기적 이벤트에 활용.
   - leauge_id 의 경우 정렬 조건이 아닌 리더보드 그룹 배정 시 커버링 인덱스로 사용하기 위해 붙임.

<h2>user_stats 테이블</h2>

<p>사용자 통계 저장 테이블</p>

| 이름        | 타입        | 제약조건 | 기본값            | 설명                                                                                                                                                                       |
| ----------- | ----------- | -------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id          | BIGINT      | NOT NULL |                   | PK, FK, 유저 식별 번호   |
| xp         | INT      | NOT NULL | 0                 | 누적 획득 경험치        |
| solved_cnt  | INT         | NOT NULL | 0                 | 누적 해결 문제 수      |                                                                                                                                                  
| solving_cnt | INT         | NOT NULL | 0                 | 도전 중인 문제 수      |                                                                                                                                                    
| streak      | INT         | NOT NULL | 0                 | 연속 문제 해결 일 수    |
| created_at  | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                                                                                                                                                                  |
| updated_at  | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 최근갱신 시간                                                                                                                                                              |
| deleted_at  | TIMESTAMP   | NULL     |                   | 탈퇴 일시                                                                                                                                                                  |            


<h2>social_login 테이블</h2>

| 이름             | 타입         | 제약조건 | 기본값            | 설명                       |
| ---------------- | ------------ | -------- | ----------------- | -------------------------- |
| id               | BIGINT       | NOT NULL |                   | PK                         |
| user_id          | BIGINT       | NOT NULL |                   | FK(user)                   |
| provider_name    | VARCHAR(20)  | NOT NULL |                   | 소셜 로그인 제공 플랫폼    |
| provider_user_id | VARCHAR(255) | NOT NULL |                   | 소셜 로그인 인증           |
| is_deleted       | BOOLEAN      | NOT NULL | FALSE             | 소셜 로그인 수단 제거 여부 |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |
| deleted_at       | TIMESTAMP    | NULL     |                   | 소셜 로그인 수단 제거 일시 |

**소셜로그인 테이블 분리**

- 기획에서 카카오 소셜 로그인 이외의 로그인 수단 제공하지 않고 있지만 추후 로그인 수단의 확장성을 고려하여 user table 과 분리. 동일 사용자가 다른 소셜로그인(이메일)로 로그인 할 경우 어떻게 처리 할지 정책, 구현의 고려사항이 있음.

### 인덱스

1. (provider_name, provider_user_id)
   - 소셜 로그인 정보로 user_id 를 찾음.

<h2>refresh_token 테이블</h2>

| 이름        | 타입         | 제약조건 | 기본값 | 설명           |
| ----------- | ------------ | -------- | ------ | -------------- |
| id          | BIGINT       | NOT NULL |        | PK             |
| user_id     | BIGINT       | NOT NLL  |        | FK(user)       |
| token_value | VARCHAR(255) | NOT NULL |        | 토큰 정보      |
| expires_at  | TIMESTAMP    | NOT NULL |        | 토큰 만료 시간 |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

**리프레시 토큰의 서버 측 저장**

- 무효화, 재사용 탐지를 위함.
- 추후 redis로 이관 또는 복합사용 예정.

### 인덱스

1. (expires_at)

   - 만료된 토큰 주기적 정리(Cron) 를 빠르게 하기 위함
   - `WHERE expires_at < NOW()` 를 빠르게 스캔하기 위해 사용.

2. (token_value)
   - 요청자 토큰 조회

<h2>avatar 테이블</h2>

| 이름 | 타입        | 제약조건 | 기본값 | 설명 |
| ---- | ----------- | -------- | ------ | ---- |
| id   | INT      | NOT NULL |        | PK   |
| name | VARCHAR(10) | NOT NULL |        |      |
| image_url | VARCHAR(10) | NOT NULL | | |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

**아바타 이미지 파일 또는 파일 url 이 테이블에 없음**

- 유저가 사용가능한 아바타의 종류가 몇 없기 때문에 css에 모든 아바타 이미지를 함께 보내 프런트에서 그리도록 처리. (아바타 6종으로 기획)

<h2>daily_solved_count 테이블</h2>

<p>일일 해결 문제 수</p>

| 이름        | 타입   | 제약조건 | 기본값       | 설명              |
| ----------- | ------ | -------- | ------------ | ----------------- |
| id          | BIGINT | NOT NULL |              | PK, 식별자        |
| user_id     | BIGINT | NOT NULL |              | FK(user), 회원 ID |
| solved_count | INT | NOT NULL |              | 일일 해결 문제 수 |
| date        | DATE   | NOT NULL | CURRENT_DATE | 날짜              |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

- UNIQUE(user_id, date)
- date는 년월일만 저장 (추후 날짜 변경 기준 조정 가능)

<h2>quest 테이블</h2>

<p>유저에게 발급할 퀘스트 테이블</p>

| 이름         | 타입                                        | 제약조건 | 기본값            | 설명                                                   |
| ------------ | ------------------------------------------- | -------- | ----------------- | ------------------------------------------------------ |
| id           | INT                                      | NOT NULL |                   | PK                                                     |
| title        | VARCHAR(255)                                | NOT NULL |                   | 퀘스트 이름                                            |
| requirements | JSON                                        | NOT NULL |                   | 퀘스트 완료 조건                                       |
| reward       | INT                                         | NOT NULL |                   | 보상이 복합적으로 구성되는 경우 추후 테이블 분리 가능. |
| type         | ENUM('NONE', 'DAILY', 'WEEKLY', 'SURPRISE') | NOT NULL | ‘NONE’            | 퀘스트 유형                                            |
| duration     | INT                                         | NOT NULL |                   | 퀘스트 수행 기간                                       |
| created_at   | TIMESTAMP                                   | NOT NULL | CURRENT_TIMESTAMP |                                                        |
| updated_at    | TIMESTAMP                                   | NOT NULL | CURRENT_TIMESTAMP |                                                        |

### 인덱스

1. (is_deleted, type)
   - 매일 정해진 시간 `is_deleted is FALSE and type = 'DAILY'` 인 퀘스트들을 전체 활성 유저에게 발급.
   - 매주 정해진 시간 `is_deleted is FALSE and type = 'WEEKLY'` 인 퀘스트들을 전체 활성 유저에게 발급.
   - 기습 퀴즈 이벤트 시 `is_deleted is FALSE and type = 'SURPRISE'` 인 퀘스트를 전체 활성 유저에게 발급.
   - 비활성 유저의 경우 접속 시 발급.

<h2>user_quest 테이블</h2>

<p>퀘스트 진행도</p>

| 이름       | 타입                                        | 제약조건 | 기본값            | 설명             |
| ---------- | ------------------------------------------- | -------- | ----------------- | ---------------- |
| id         | BIGINT                                      | NOT NULL |                   | PK               |
| user_id    | BIGINT                                      | NOT NULL |                   | FK               |
| quest_id   | INT                                      | NOT NULL |                   | FK               |
| status     | ENUM('IN_PROGRESS', 'COMPLETED', 'CLAIMED') | NOT NULL |                   | 퀘스트 진행 상태 |
| expires_at | TIMESTAMP                                   | NOT NULL |                   |                  |
| created_at | TIMESTAMP                                   | NOT NULL | CURRENT_TIMESTAMP |                  |

- 각 유저에게 발급된 퀘스트.
- 메인페이지의 퀘스트 목록, 기습퀴즈 이벤트 팝업을 통해 확인.

### 인덱스

1. (user_id, is_expired)
   - 메인페이지에서 유저에게 발급된 유효한 퀘스트를 조회.

<h2>analysis_report 테이블</h2>

사용자에게 제공된 AI 분석 리포트

| 이름        | 타입      | 제약조건 | 기본값            | 설명              |
| ----------- | --------- | -------- | ----------------- | ----------------- |
| id          | BIGINT    | NOT NULL |                   | PK, 식별자        |
| user_id     | BIGINT    | NOT NULL |                   | FK(user), 회원 ID |
| content     | JSON      | NOT NULL |                   | 리포트 본문       |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

# 문제 도메인

## problem **☑️**

알고리즘 문제 정보와 AI 챗봇이 활용할 답변 가이드를 저장하는 테이블

| 이름         | 타입         | 제약조건 | 기본값 | 설명                                  |
| ------------ | ------------ | -------- | ------ | ------------------------------------- |
| id           | BIGINT       | NOT NULL |        | PK                                    |
| title        | VARCHAR(255) | NOT NULL |        | 문제 제목                             |
| content      | TEXT         | NOT NULL |        | 문제 본문(마크다운 형식)              |
| level        | VARCHAR(20)  | NOT NULL |        | 문제 난이도 (’1’, ‘2’, ‘3’, ‘4’, ‘5’) |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

### 타입 선택 이유

- `level` :
  - 현재는 숫자 기반 난이도를 사용하고 있지만, 추후 문자열 기반 난이도로 확장될 가능성을 고려하여 VARCHAR 선택
- `content` :
  - 단순 렌더링 용도의 비정형 텍스트이며 길이 제한이 없어 TEXT 선택

### 인덱스 전략

1. (`level`)
   1. 난이도로 문제를 필터링할 때 사용

### 향후 확장성

1. 문제 본문(content)을 객체 스토리지(S3)로 이전
   1. 문제 수 증가 시 DB 스토리지가 부담될 우려 존재
   2. DB에는 객체 URL 등의 메타데이터만 유지하고 본문은 객체 스토리지에 저장하는 방향으로 확장 가능
2. 문제 제목 검색 시 사용할 FULLTEXT INDEX 생성
   1. 현재로서는 검색 기능이 핵심이 아니라고 판단해 LIKE 기반 검색 수행
   2. 추후 문제 수 증가로 인해 LIKE 기반 검색 성능이 병목이 되는 시점에 FULLTEXT INDEX를 도입할 예정

## **algorithm_tag 테이블 ☑️**

<p>알고리즘 태그(분류)를 저장하는 테이블</p>

| 이름 | 타입         | 제약조건         | 기본값 | 설명               |
| ---- | ------------ | ---------------- | ------ | ------------------ |
| id   | INT       | NOT NULL         |        | PK                 |
| name | VARCHAR(100) | NOT NULL, UNIQUE |        | 알고리즘 태그 이름 |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

### 인덱스 전략

1. (`name`)
   1. 알고리즘 태그로 문제를 필터링할 때 사용

## problem_algorithm_tag **테이블 ☑️**

문제와 알고리즘 태그의 다대다 관계를 해소하는 중간 테이블

| 이름             | 타입   | 제약조건 | 기본값 | 설명                                         |
| ---------------- | ------ | -------- | ------ | -------------------------------------------- |
| id               | BIGINT | NOT NULL |        | PK                                           |
| problem_id       | BIGINT | NOT NULL |        | FK(problem), 문제 ID                         |
| algorithm_tag_id | INT | NOT NULL |        | FK(algorithm_tag), 알고리즘 태그 ID |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |

### UNIQUE 제약

1. `(problem_id, algorithm_tag_id)`
   1. 동일 문제에 동일 태그 중복 방지

### 인덱스 전략

1. `(algorithm_tag_id, problem_id)`
   - 알고리즘 태그로 문제를 필터링할 때 사용

## **quiz 테이블 ☑️**

문제별 퀴즈 정보를 저장하는 테이블

| 이름       | 타입         | 제약조건 | 기본값 | 설명                 |
| ---------- | ------------ | -------- | ------ | -------------------- |
| id         | BIGINT       | NOT NULL |        | PK                   |
| problem_id | BIGINT       | NOT NULL |        | FK(problem), 문제 ID |
| quiz_tag_id | INT       | NOT NULL |        | FK(quiz_tag), 퀴즈 유형 ID |
| question   | VARCHAR(255) | NOT NULL |        | 퀴즈 질문            |
| choices     | JSON         | NOT NULL |        | 객관식 선지          |
| answer_index | INT | NOT NULL | 정답 번호 |
| sequence   | INT          | NOT NULL |        | 문제 내 퀴즈 순서    |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

### 타입 선택 이유

- `choices` :
  - 퀴즈에만 종속된 정적 데이터
  - JOIN 비용을 줄이고 조회를 단순화하기 위해 JSON 선택

### 인덱스

1. (`problem_id`)
   1. 문제의 퀴즈를 조회할 때 사용.
   2. 한 문제에 퀴즈의 개수가 많지 않으므로 (10개 이하) sequence는 인덱스를 걸지 않음.

## **quiz_tag 테이블 ☑️**

| 이름        | 타입   | 제약조건 | 기본값 | 설명                                |
| ----------- | ------ | -------- | ------ | ----------------------------------- |
| id          | INT | NOT NULL |        | PK                                  |
| name | VARCHAR(50) | NULL | | 유형 이름 | 
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

### UNIQUE 제약

1. (`quiz_id`, `quiz_tag_id`)
   1. 동일 퀴즈에 동일 태그 중복 방지

## **summary_card 테이블 ☑️**

문제별 요약 카드(문제 독해 능력을 파악하는 퀴즈) 정보를 저장하는 테이블

| 이름       | 타입   | 제약조건 | 기본값 | 설명                 |
| ---------- | ------ | -------- | ------ | -------------------- |
| id         | BIGINT | NOT NULL |        | PK                   |
| problem_id | BIGINT | NOT NULL |        | FK(problem), 문제 ID |
| summary_card_tag_id | INT | NOT NULL |        | FK(summary_card_tag), 문제 요약 카드 태그 ID |
| choices   | JSON   | NOT NULL |        | 요약 카드 선지       |
| answer_index | INT | NOT NULL | | 정답 번호 |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

### 인덱스 전략

1. `(problem_id)`
   1. 특정 문제의 요약 카드 조회할 때 사용

### 타입 선택 이유

- `choices` :
  - 요약 카드에만 종속된 정적 데이터
  - JOIN 제거 및 조회 단순화를 위해 JSON 선택

## **summary_card_tag 테이블**

<p>문제 요약 카드의 각 문단의 질문 유형</p>

| 이름         | 타입      | 제약조건 | 기본값            | 설명                 |
| ------------ | --------- | -------- | ----------------- | -------------------- |
| id           | INT    | NOT NULL |                   | PK                   |
| name | VARCHAR(100)   | NOT NULL |                   | |
| sequence       | INT    | NOT NULL | | 문단 순서                  |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

## **popular_problem 테이블 ☑️**

지난 1시간 동안 가장 많이 조회된 문제(인기 문제)를 저장하는 테이블

| 이름         | 타입      | 제약조건 | 기본값            | 설명                 |
| ------------ | --------- | -------- | ----------------- | -------------------- |
| id           | BIGINT    | NOT NULL |                   | PK                   |
| problem_id   | BIGINT    | NOT NULL |                   | FK(problem), 문제 ID |
| view_count   | INT       | NOT NULL |                   | 조회 수              |
| window_start | TIMESTAMP | NOT NULL |                   | 집계 시작 시각       |
| window_end   | TIMESTAMP | NOT NULL |                   | 집계 종료 시각       |
| created_at   | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 저장 시각            |

### 테이블 목적

- 인기 문제를 조회하기 위해 매번 `problem_view_history` 테이블에서 COUNT 연산을 수행하지 않도록 집계 결과를 별도 테이블에 저장함.

### 집계 방식

- 1시간마다 배치 작업으로 직전 1시간 동안의 조회 로그를 집계하여, 조회 수가 가장 높은 문제 1개를 본 테이블에 저장
- 중복 집계 방지를 위해 집계 대상에 집계 종료 시각은 포함하지 않음

### 인덱스 전략

1. (`window_end DESC`)
   - 최신 집계 결과만 조회할 때 사용

### 향후 확장 요소

1. Redis를 활용한 집계 주기 단축
   1. 현재는 시스템 부하를 줄이기 위해 실시간 인기 문제가 아닌 지난 1시간 동안의 인기 문제만 제공
   2. 추후 Redis를 도입하면 조회 수를 실시간으로 집계하여 인기 문제 집계 주기를 더 짧게 가져갈 수 있도록 확장 가능
   3. 집계 결과를 주기적으로 `popular_problem` 테이블에 영속화하여, 장애 발생 시 복구 가능하도록 설계

## **bookmark 테이블 ☑️**

사용자가 북마크한 문제를 저장하는 테이블

| 이름       | 타입      | 제약조건 | 기본값            | 설명                 |
| ---------- | --------- | -------- | ----------------- | -------------------- |
| id         | BIGINT    | NOT NULL |                   | PK                   |
| user_id    | BIGINT    | NOT NULL |                   | FK(user), 사용자 ID  |
| problem_id | BIGINT    | NOT NULL |                   | FK(problem), 문제 ID |
| created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성 시각            |

### UNIQUE 제약

1. (`user_id`, `problem_id`)
   1. 동일 사용자의 동일 문제 북마크 방지

## **custom_problem 테이블 ☑️**

사용자가 직접 생성한 커스텀 문제 정보를 저장하는 테이블

| 이름       | 타입         | 제약조건 | 기본값            | 설명                       |
| ---------- | ------------ | -------- | ----------------- | -------------------------- |
| id         | BIGINT       | NOT NULL |                   | PK                         |
| user_id    | BIGINT       | NOT NULL |                   | FK(user), 생성한 사용자 ID |
| title      | VARCHAR(255) | NOT NULL |                   | 문제 제목                  |
| content    | JSON         | NOT NULL |                   | 문제 본문                  |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

## **custom_quiz 테이블 ☑️**

사용자가 직접 생성한 커스텀 문제의 퀴즈 정보를 저장하는 테이블

| 이름              | 타입         | 제약조건 | 기본값 | 설명                               |
| ----------------- | ------------ | -------- | ------ | ---------------------------------- |
| id                | BIGINT       | NOT NULL |        | PK                                 |
| custom_problem_id | BIGINT       | NOT NULL |        | FK(custom_problem), 생성된 문제 ID |
| question          | VARCHAR(255) | NOT NULL |        | 퀴즈 질문                          |
| choices            | JSON         | NOT NULL |        | 객관식 선지                        |
| answer_index | INT | NOT NULL | | 정답 번호 |
| sequence          | INT          | NOT NULL |        | 문제 내 퀴즈 순서                  |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

## **custom_summary_card 테이블 ☑️**

사용자가 직접 생성한 커스텀 문제의 요약 카드 정보를 저장하는 테이블

| 이름              | 타입   | 제약조건 | 기본값 | 설명                               |
| ----------------- | ------ | -------- | ------ | ---------------------------------- |
| id                | BIGINT | NOT NULL |        | PK                                 |
| custom_problem_id | BIGINT | NOT NULL |        | FK(custom_problem), 생성된 문제 ID |
| choices | JSON | NOT NULL | | 선지 | 
| answer_index | INT | NOT NULL | | 정답 번호 |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

## **recommended_problem 테이블**

사용자에게 제공할 AI 추천 문제 테이블

- 매일 새벽 기존 추천 문제들을 is_done 처리하고 AI API에 새로 문제를 요청.
- 사용자별 미해결 추천 문제가 1개 이하로 남았을 때 AI API에 새로 5문제를 요청.

| 이름           | 타입      | 제약조건 | 기본값            | 설명                           |
| -------------- | --------- | -------- | ----------------- | ------------------------------ |
| id             | BIGINT    | NOT NULL |                   | PK                             |
| user_id        | BIGINT    | NOT NULL |                   | FK(user), 추천 대상 사용자 ID  |
| problem_id     | BIGINT    | NOT NULL |                   | FK(problem), 추천 대상 문제 ID |
| recommended_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 추천 시각                      |
| is_done        | BOOLEAN   | NOT NULL | FALSE             | 해결 또는 기간 만료시 TRUE     |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

### **인덱스 전략**

1. (`user_id`, `is_done`)
   1. 사용자별 미해결 문제를 조회할 때 사용


## **problem_submit_history 테이블**

<p>사용자의 문제 제출 이력을 저장하는 테이블</p>

| 이름         | 타입        | 제약조건 | 기본값            | 설명                        |
| ------------ | ----------- | -------- | ----------------- | --------------------------- |
| id           | BIGINT      | NOT NULL |                   | PK                          |
| user_id      | BIGINT      | NOT NULL |                   | FK(user), 제출한 사용자 ID  |
| problem_id   | BIGINT      | NOT NULL |                   | FK(problem), 문제 ID        |
| result       | VARCHAR(20) | NOT NULL |                   | 제출 결과 (PASSED, FAILED), |
| created_at | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 제출 시각                   |

### 인덱스 전략

1. (`user_id`, `result`, `created_at`)
   1. 사용자가 맞춘 문제, 틀린 문제를 조회할 때 사용

## **quiz_submit_history 테이블**

사용자의 퀴즈 제출 이력을 저장하는 테이블

| 이름         | 타입        | 제약조건 | 기본값            | 설명                        |
| ------------ | ----------- | -------- | ----------------- | --------------------------- |
| id           | BIGINT      | NOT NULL |                   | PK                          |
| user_id      | BIGINT      | NOT NULL |                   | FK(user), 제출한 사용자 ID  |
| quiz_id      | BIGINT      | NOT NULL |                   | FK(quiz), 퀴즈 ID           |
| result       | VARCHAR(20) | NOT NULL |                   | 제출 결과 (PASSED, FAILED), |
| created_at | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 제출 시각                   |

## **summary_card_submit_history 테이블**

사용자의 요약 카드 제출 이력을 저장하는 테이블

| 이름                         | 타입        | 제약조건 | 기본값            | 설명                                                  |
| ---------------------------- | ----------- | -------- | ----------------- | ----------------------------------------------------- |
| id                           | BIGINT      | NOT NULL |                   | PK                                                    |
| user_id                      | BIGINT      | NOT NULL |                   | FK(user), 제출한 사용자 ID                            |
| summary_card_id              | BIGINT      | NOT NULL |                   | FK(summary_card), 요약 카드 ID                        |
| result                       | VARCHAR(20) | NOT NULL |                   | 제출 결과 (PASSED, FAILED),                           |
| created_at                 | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 제출 시각                                             |

## **problem_view_history 테이블**

사용자의 문제 조회 이력을 저장하는 테이블

| 이름       | 타입      | 제약조건 | 기본값            | 설명                 |
| ---------- | --------- | -------- | ----------------- | -------------------- |
| id         | BIGINT    | NOT NULL |                   | PK                   |
| user_id    | BIGINT    | NOT NULL |                   | FK(user), 사용자 ID  |
| problem_id | BIGINT    | NOT NULL |                   | FK(problem), 문제 ID |
| created_at  | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 마지막 조회 시각     |

- UNIQUE(user_id, problem_id)

### 인덱스 전략

1. (`created_at`)
   1. `popular_problem` 테이블에 저장할 지난 1시간 인기 문제를 저장할 때 사용

### redis로 이관 예정

- 실시간 인기 문제를 위한 최근 1시간 기록만 필요.
- 쓰기가 빈번.

<h2>chatbot_attempt 테이블</h2>

| 이름         | 타입         | 제약조건 | 기본값            | 설명                                     |
| ------------ | ------------ | -------- | ----------------- | ---------------------------------------- |
| id           | BIGINT       | NOT NULL |                   | PK, 식별자                               |
| user_id      | BIGINT       | NOT NULL |                   | FK(user), 회원 ID                        |
| problem_id   | BIGINT       | NOT NULL |                   | FK(problem), 문제 ID                     |
| current_node         | VARCHAR(20)  | NOT NULL |                   | ENUM(BACKGROUND, GOAL, RULE, CONSTRAINT) |
| status         | VARCHAR(20)  | NOT NULL |                   | 세션 상태, EUM(ACTIVE, EXPIRED) |
| expires_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 유효 기간                  |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

<h2>chatbot_conversation 테이블</h2>

| 이름         | 타입         | 제약조건 | 기본값            | 설명                                     |
| ------------ | ------------ | -------- | ----------------- | ---------------------------------------- |
| id           | BIGINT       | NOT NULL |                   | PK, 식별자                               |
| attempt_id      | BIGINT       | NOT NULL |                   | FK(chatbot_attempt), 챗봇 세션 ID                        |
| ai_message   | VARCHAR(500) | NULL     |                   | AI가 보낸 메시지                         |
| user_message | VARCHAR(500) | NULL     |                   | 회원이 보낸 메시지                       |
| node         | VARCHAR(20)  | NOT NULL |                   | ENUM(BACKGROUND, GOAL, RULE, CONSTRAINT) |
| is_correct         | BOOLEAN  | NOT NULL |                   | 노드 정답 여부 |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

<ul>
<li>마이페이지 내 AI 분석 리포트 생성을 위한 데이터로 활용.</li>
<li>{유저 메시지, 챗봇 답변} 순서 쌍을 저장.</li>
<li>node (대화 단계, 풀이 단계) 정보를 포함.</li>
</ul>
<p><strong>인덱스</strong></p>
<ol>
<li>(user_id, created_at)
<ul>
<li>유저와 챗봇의 대화 히스토리를 시간 순으로 AI에게 전달.</li>
</ul>
</li>
</ol>

<h2>user_problem_result 테이블</h2>

<p>유저의 해결한 문제와 도전중인 문제를 기록</p>

| 이름       | 타입    | 제약조건 | 기본값 | 설명              |
| ---------- | ------- | -------- | ------ | ----------------- |
| id         | BIGINT  | NOT NULL |        | PK, 식별자        |
| user_id    | BIGINT  | NOT NULL |        | FK(user), 회원 ID |
| problem_id | BIGINT  | NOT NULL |        | FK, 문제 ID       |
| is_solved  | BOOLEAN | NOT NULL |        | 해결 여부         |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

- UNIQUE(user_id, problem_id)

## **user_quiz_attempt 테이블**

사용자의 퀴즈 시도 세션을 저장하는 테이블

| 이름         | 타입        | 제약조건 | 기본값            | 설명                        |
| ------------ | ----------- | -------- | ----------------- | --------------------------- |
| id           | BIGINT      | NOT NULL |                   | PK                          |
| user_id      | BIGINT      | NOT NULL |                   | FK(user), 제출한 사용자 ID  |
| problem_id      | BIGINT      | NOT NULL |                   | FK(problem), 문제 ID           |
| status       | VARCHAR(20) | NOT NULL |                   | 제출 결과 (IN_PROGRESS, COMPLETED, ABANDONED), |
| abandoned_at | TIMESTAMP   |  | | 만료 시각                   |
| completed_at | TIMESTAMP   |  | | 완료 시각                   |
| created_at | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 생성 시각                   |
| updated_at | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 마지막 업데이트 시각                   |

## **user_quiz_result 테이블**

사용자의 퀴즈 시도 세션 내 제출 결과를 저장하는 테이블

| 이름         | 타입        | 제약조건 | 기본값            | 설명                        |
| ------------ | ----------- | -------- | ----------------- | --------------------------- |
| id           | BIGINT      | NOT NULL |                   | PK                          |
| attempt_id      | BIGINT      | NOT NULL |                   | FK(user_quiz_attempt), 퀴즈 시도 세션 ID  |
| quiz_id      | BIGINT      | NOT NULL |                   | FK(quiz), 퀴즈 ID           |
| idempotency_key      | VARCHAR(128)      | NOT NULL |                   | 멱등키           |
| is_correct       | BOOLEAN | NOT NULL |                   | 정답 여부, |
| created_at | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 생성 시각                   |
| updated_at | TIMESTAMP   | NOT NULL | CURRENT_TIMESTAMP | 마지막 업데이트 시각                   |


# 리더보드 도메인

<h3>추후 redis Zset 적용</h3>

- 인덱스에 따라 순서를 확인할 수 있어 실시간 리더보드 제공 가능.

<h2>leaderboard 테이블</h2>

<p>사용자의 주간 경험치 획득량을 실시간으로 업데이트 하는 테이블</p>

| 이름       | 타입      | 제약조건 | 기본값            | 설명                |
| ---------- | --------- | -------- | ----------------- | ------------------- |
| id         | BIGINT    | NOT NULL |                   | PK                  |
| user_id    | BIGINT    | NOT NULL |                   | FK(user)            |
| group_id   | BIGINT    | NOT NULL |                   | FK(group) 소속 그룹 |
| weekly_xp | INT    | NOT NULL | 0                 | 주간 경험치 획득량  |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |

- UNIQUE(user_id) .
- 주간 시작 시점 전체 활성 유저의 league_id 정보를 토대로 그룹을 배정하고 리더보드 테이블에 insert.
- weekly_xp : 유저의 이번주 획득 xp를 트래킹 해서 저장. 메인페이지에서 노출.
- weekly_xp 이외에는 생성 이후 업데이트 되는 컬럼이 없기 때문에 updated_at은 유저가 마지막으로 경험치를 획득한 시간이 된다.
- 주기적(1시간 간격)으로 스냅샷을 저장.
- 시즌 중간 새로 회원가입한 유저는 다음 시즌 시작 전까지 리더보드 테이블에서 조회되지 않음
- 리더보드 조회시 스냅샷을 user table과 join 해서 닉네임을 가져옴. 향후 rps가 높아질 경우 닉네임의 반정규화 고려 가능.

### 인덱스

1. UNIQUE(user_id)
   - 스냅샷 생성을 위해 이번 시즌(주차) 모든 참여자 정보를 조회.
   - 유저의 주간 획득 경험치량을 조회, 업데이트

<h2>leaderboard_snapshot 테이블</h2>

| 이름         | 타입      | 제약조건 | 기본값            | 설명                         |
| ------------ | --------- | -------- | ----------------- | ---------------------------- |
| snapshot_id  | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |  PK. 스냅샷 시점             |
| user_id      | BIGINT    | NOT NULL |                   | PK,FK. 사용자 ID             |
| season_id | BIGINT | NOT NULL | | |
| group_id | BIGINT | NOT NULL | | |
| weekly_xp | INT | NOT NULL | | |
| global_rank | INT | NOT NULL | | |
| league_rank | INT | NOT NULL | | |
| group_rank | INT | NOT NULL | | |
| created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성 일시 |


- snapshot의 weekly_xp는 스냅샷 시점의 weekly_xp.
- 주기적으로(1시간) 원본 리더보드의 모든 데이터를 DENSE_RANK를 통해 전체, 리그, 그룹 순위를 붙여 스냅샷 테이블에 INSERT.
- 순위 정렬 기준은 `weekly_xp DESC, updated_at ASC, user_id ASC`
- 리더보드 조회를 위해 인덱스에 `weekly_xp`를 추가해서 커버링 인덱스 활용.
- ~~스냅샷 테이블에는 FK를 걸지 않음 : INSERT 속도가 빨라짐, 테이블 크기가 커질 경우 파티셔닝 하기 용이함.~~
- 쓰기 보다 읽기가 많은 테이블이며 순위표 조회시 user_id를 통해 user.nickname 을 가져와야 하기 때문에 FK를 걸어줌.
- 테이블 크기가 커지는 것의 근복적인 원인이 지나치게 많은 데이터기 대문에 파티셔닝이 아닌 비즈니스 로직 레벨에서 해결.
- 주간 종료시 리더보드 스냅샷의 group_rank와 league_id 바탕으로 각 유저의 userDB의 league_id 업데이트.
- snapshot의 league_id 에는 FK 없음.

### 인덱스

1. (snapshot_id, user_id)
1. (snapshot_id, global_rank, weekly_xp)
2. (snapshot_id, league_id, league_rank, weekly_xp)
3. (snapshot_id, group_id, group_rank, weekly_xp)

<h2>season 테이블</h2>

<p>리그 시즌(주차) 정보 테이블</p>

| 이름      | 타입      | 제약조건 | 기본값                  | 설명           |
| --------- | --------- | -------- | ----------------------- | -------------- |
| id        | BIGINT    | NOT NULL |                         | PK             |
| starts_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP       | 주차 시작 시간 |
| ends_at   | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP+1WEEK | 주차 종료 시간 |
| created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성 일시 |

<h2>league 테이블</h2>

<p>리그 정보 테이블</p>

| 이름 | 타입        | 제약조건 | 기본값 | 설명       |
| ---- | ----------- | -------- | ------ | ---------- |
| id   | INT      | NOT NULL |        | PK         |
| name | VARCHAR(20) | NOT NULL |        | 리그 명칭  |
| logo_url | VARCHAR(500) | NOT NULL | | 리그 아이콘 이미지 URL |
| created_at       | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 일시                  |
| updated_at        | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 일시                  |


### 리그를 enum이 아닌 테이블로 관리하는 이유

- 추후 리그의 명칭, 단계 수 등의 개편이 있을 수 있음.


<h2>group 테이블</h2>

<p>그룹 정보 테이블</p>
<p>매 시즌(주차) 시작 마다 그룹들이 생성되며 각 그룹은 같은 리그에 소속된 유저 약 50명을 포함.</p>
- 리그별 그룹 크기는 추후 조정 가능.

| 이름       | 타입      | 제약조건 | 기본값            | 설명 |
| ---------- | --------- | -------- | ----------------- | ---- |
| id         | BIGINT    | NOT NULL |                   | PK   |
| season_id  | BIGINT    | NOT NULL |                   | FK   |
| league_id  | INT    | NOT NULL |                   | FK   |
| created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP |      |

<h2>leaderboard_snapshot_run 테이블</h2>

<p>리더보드 스냅샷의 생성 시간 기준으로 고유 번호를 붙힘</p>

| 이름        | 타입      | 제약조건 | 기본값            | 설명               |
| ----------- | --------- | -------- | ----------------- | ------------------ |
| id          | BIGINT    | NOT NULL |                   | PK                 |
| snapshot_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | snapshot 생성 시간 |

### 인덱스

1. (snapshot_at) : 히스토리 관리

<h3>snapshot_at을 사용하지 않고 테이블로 분리한 이유</h3>

- 스냅샷의 동일 시점을 보장
- 시간 정보는 정밀도, 타임존, 표현 형식 등의 이슈로 PK로 쓰기 적합하지 않음.
- 필요시 leaderboard_snapshot_run 테이블에 재시도 로직을 위한 status 컬럼이나 로깅을 위한 row_count 등의 기록 컬럼을 추가하고 아카이빙 할 수 있음.

# 채팅 도메인

## chat_room **테이블 ✅**

채팅방의 정보를 저장하는 테이블

| 이름                 | 타입         | 제약조건 | 기본값            | 설명                  |
| -------------------- | ------------ | -------- | ----------------- | --------------------- |
| id                   | BIGINT       | NOT NULL |                   | PK                    |
| title                | VARCHAR(100) | NOT NULL |                   | 채팅방 제목           |
| password             | VARCHAR(100) |          |                   | 비공개 방 비밀번호    |
| participant_count    | INT          | NOT NULL |                   | 참가자 수             |
| last_message_id      | BIGINT       | NOT NULL | 0                 | 최신 메시지 ID        |
| last_message_preview | VARCHAR(50)  |          |                   | 최신 메시지 미리 보기 |
| last_message_at      | TIMESTAMP    |          |                   | 최신 채팅 시각        |
| is_deleted           | BOOLEAN      | NOT NULL |                   | 삭제 여부             |
| created_at           | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 시각             |
| updated_at           | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 시각             |
| deleted_at           | TIMESTAMP    |          |                   | 삭제 시각             |

### 반정규화 목적

- 채팅방 목록은 조회 빈도가 매우 높음. 따라서 목록 조회 시 복잡한 JOIN, COUNT, 정렬 연산을 최소화하기 위해 파생 데이터를 반정규화하여 저장함.
- `participant_count` :
  - 채팅방 목록에서 참가자 수를 표시하기 위해 매번 `chat_room_participant` 테이블을 집계하는 비용을 제거
- `last_message_id, last_message_preview, last_message_at` :
  - 채팅방 목록에서 최신 메시지 표시 및 최신 채팅 순 정렬을 위해 `chat_message` 테이블에 대한 JOIN 또는 서브쿼리 없이 단일 테이블을 조회

### 인덱스 전략

1. (`is_deleted`, `last_message_at DESC`, `last_message_id DESC`)
   1. 존재하는 채팅방 목록을 최신 채팅 순으로 정렬할 때 사용

### 향후 확장 요소

1. 채팅방 검색 시 사용할 FULLTEXT INDEX 생성
   1. 초기에는 채팅방 수가 많지 않아 검색 성능이 비교적 중요하지 않고, 오히려 쓰기 비용만 늘어난다고 판단
   2. 채팅방 수 증가로 인해 LIKE 기반 검색 성능이 병목이 되는 시점에 FULLTEXT INDEX를 도입할 예정

## chat_room_participant **테이블 ✅**

채팅방 참가자 정보를 관리하는 테이블

| 이름                 | 타입      | 제약조건 | 기본값            | 설명                                             |
| -------------------- | --------- | -------- | ----------------- | ------------------------------------------------ |
| id                   | BIGINT    | NOT NULL |                   | PK                                               |
| user_id              | BIGINT    | NOT NULL |                   | FK(user), 참가자 ID                              |
| chat_room_id         | BIGINT    | NOT NULL |                   | FK(chat_room), 참가한 채팅방 ID                  |
| joined_message_id    | BIGINT    | NOT NULL | 0                 | 사용자가 채팅방에 입장한 시점의 마지막 메시지 ID |
| last_read_message_id | BIGINT    | NOT NULL | 0                 | 사용자가 채팅방에서 마지막으로 읽은 메시지 ID    |
| is_joined            | BOOLEAN   | NOT NULL |                   | 입장 여부                                        |
| joined_at            | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 입장 시각                                        |
| leaved_at            | TIMESTAMP |          |                   | 퇴장 시각                                        |
| created_at           | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 시각             |
| updated_at           | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 시각             |

### 반정규화 목적

- 채팅방 목록 조회 빈도가 매우 높음. 따라서 `chat_message` 테이블을 매번 조회하여 최신 메시지 읽음 여부를 계산하지 않도록 파생 데이터를 반정규화하여 저장함.
- `last_read_message_id` :
  - 채팅방 목록 조회 시, `chat_message` 테이블에 대한 COUNT, ORDER BY, 서브쿼리 없이 `chat_room.last_message_id` 와의 단순 비교만으로 읽음 여부를 O(1)에 판단 가능
  - 읽지 않은 메시지 수를 직접 저장하는 방법에 비해 동시성 문제 및 정합성 관리 비용을 최소화

### UNIQUE 제약

1. (`user_id`, `chat_room_id`)
   1. 한 사용자는 동일 채팅방에 동시에 한 번만 입장 가능

### 인덱스 전략

1. (`user_id`, `is_joined`, `chat_room_id`)
   1. 사용자가 입장한 채팅방 목록을 조회할 때 사용

### 향후 확장 요소

1. 읽음 여부가 아닌 읽지 않은 메시지 수를 조회
   1. 현재는 채팅방 목록 조회 시 복잡한 연산을 최소화하기 위해 단순히 최신 메시지 읽음 여부만 제공하고 있음
   2. 추후 Redis 등의 캐시 저장소 도입 시 사용자의 채팅방별 읽지 않은 메시지 수를 제공할 수 있을 것으로 기대

## chat_message **테이블 ✅**

채팅방 내 메시지 정보를 관리하는 테이블

| 이름         | 타입         | 제약조건 | 기본값            | 설명                     |
| ------------ | ------------ | -------- | ----------------- | ------------------------ |
| id           | BIGINT       | NOT NULL |                   | PK                       |
| user_id      | BIGINT       | NOT NULL |                   | FK(user), 작성자 ID      |
| chat_room_id | BIGINT       | NOT NULL |                   | FK(chat_room), 채팅방 ID |
| content      | VARCHAR(500) | NOT NULL |                   | 메시지 내용              |
| is_deleted   | BOOLEAN      | NOT NULL |                   | 삭제 여부                |
| created_at           | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 생성 시각             |
| updated_at           | TIMESTAMP    | NOT NULL | CURRENT_TIMESTAMP | 수정 시각             |
| deleted_at   | TIMESTAMP    |          |                   | 삭제 시각                |

### 인덱스 전략

1. (`chat_room_id`, `id DESC`)
   1. 채팅방 내 메시지를 최신순으로 조회할 때 사용

### 향후 확장 요소

1. 메시지를 읽지 않은 참가자 수 조회
   1. 현재는 메시지를 읽지 않은 참가자 수를 조회하려면 메시지(N)마다 참가자(M)를 대상으로 `chat_room_participant` 테이블에 대한 COUNT 연산이 발생 ⇒ O(N\*M)
   2. 추후 Redis 등의 캐시 저장소 도입 시 메시지 단위로 읽지 않은 참가자 수를 메모리에서 관리함으로써, 반복적인 COUNT 연산을 제거하고 실시간 집계를 효율적으로 처리할 수 있을 것으로 기대
