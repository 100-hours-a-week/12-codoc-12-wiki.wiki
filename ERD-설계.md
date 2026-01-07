# ERD

### [ERD Cloud](https://www.erdcloud.com/d/Nf7vn8YzZtsCQNvgZ)

# 회원 도메인

## user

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