# ERD

### [ERD Cloud](https://www.erdcloud.com/d/Nf7vn8YzZtsCQNvgZ)

# 회원 도메인

## user

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 유저 식별 번호
nickname | VARCHAR(15) | NOT NULL |   | 닉네임
exp | BIGINT | NOT NULL |   | 누적 획득 경험치
league_id | INT | NOT NULL |   | FK(league) 소속 리그
streak | INT | NOT NULL |   | 연속 문제 해결 일 수
solved_cnt | INT | NOT NULL |   | 누적 해결 문제 수
solving_cnt | INT | NOT NULL |   | 도전 중인 문제 수
avatar_id | INT | NULL |   | FK(avatar) 사용중인 프로필 아바타
streak_color | ENUM('BLUE','RED','GREEN','YELLOW','PURPLE') | NOT NULL |   | 스트릭 색상 설정 상태
daily_goal | ENUM('1','3','5') | NOT NULL |   | 일일 문제 해결 목표
init_level | ENUM('newbie','pupil','specialist','expert','master') | NOT NULL |   | 초기 설문 결과로 설정된 초기 사용자 실력 수준. 문제 풀이 데이터가 없는 사용자의 초기 상태에서 문제 추천을 위해 사용.
is_deleted | BOOLEAN | NOT NULL |   | soft delete
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성 일시
updated_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 최근갱신 시간
deleted_at | TIMESTAMP | NULL |   | 탈퇴 일시
last_access | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 최종 접속 시간

- solved_cnt, solving_cnt, league_id : 메인페이지, 마이페이지 상에서 자주 조회되는 정보를 반정규화.

**인덱스**

1. (is_deleted, last_access)
    - 전체 활성 유저 조회.
    - 활성 기준은 `is_deleted != FALSE and last_access + activate_thresold ≥ CURRENT_TIME`

## social_login

## refresh_token

## avatar

# 문제 도메인

## problem

## quiz

## summary_card

## algorithm_tag_template

## problem_algorithm_tag

## quiz_tag_template

## quiz_tag

## summary_card_tag_template

## popular_problem_ranking

# 학습 도메인

## problem_submit_history

## quiz_submit_history

## summary_card_submit_history

## chatbot_message_history

## bookmark

# 리더보드 도메인

## leaderboard

## global_leaderboard_snapshot

## league_leaderboard_snapshot

## group_leaderboard_snapshot

## season

## league

## group

# 채팅 도메인

## chat_room

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 채팅방 고유 식별자
title | VARCHAR(100) | NOT NULL |   | 제목
password | VARCHAR(100) |   |   | 비밀번호
participant_count | INT | NOT NULL |   | 참가자 수
last_chat_message_id | BIGINT |   |   | 채팅방의 마지막 채팅 메시지 ID (사용자가 읽지 않은 메시지 수 조회에 사용)
last_chat_at | TIMESTAMP |   |   | 채팅방의 마지막 채팅 시각
is_deleted | BOOLEAN | NOT NULL |   | 삭제 여부
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성 시각
updated_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 수정 시각
deleted_at | TIMESTAMP |   |   | 삭제 시각

## chat_participant

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 채팅방 참가자 고유 식별자
user_id | BIGINT | NOT NULL, UNIQUE(user_id, chat_room_id) |   | FK(user), 참가자 ID
chat_room_id | BIGINT | NOT NULL |   | FK(chat_room), 참가한 채팅방 ID
last_read_message_id | BIGINT |   |   | FK(chat_message), 참가자가 마지막으로 읽은 메시지 ID (메시지를 읽지 않은 참가자 수 계산에 사용)
is_joined | BOOLEAN | NOT NULL |   | 입장 여부
joined_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 입장 시각
leaved_at | TIMESTAMP |   |   | 퇴장 시각

## chat_message

이름 | 타입 | 제약조건 | 기본값 | 설명
-- | -- | -- | -- | --
id | BIGINT | NOT NULL |   | PK, 채팅 메시지 고유 식별자
user_id | BIGINT | NOT NULL |   | FK(user), 작성자 ID
chat_room_id | BIGINT | NOT NULL |   | FK(chat_room), 채팅방 ID
content | VARCHAR(500) | NOT NULL |   | 메시지 내용
is_deleted | BOOLEAN | NOT NULL |   | 삭제 여부
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성 시각
updated_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 수정 시각
deleted_at | TIMESTAMP |   |   | 삭제 시각

# 퀘스트 도메인

## quest_template

## user_quest

# 분석/추천 도메인

## recommend_problem

## analysis_report