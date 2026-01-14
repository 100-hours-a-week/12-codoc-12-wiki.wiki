# 목차

# API 명세서

### [API 명세서 Google Sheet](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?gid=1899921009#gid=1899921009)

---

# REST API 설계 원칙

## URI 설계

**일관된 네이밍**

- 여러 리소스가 존재하는 컬렉션 리소스는 복수형을 사용합니다. (ex. `/users`)

- 컬렉션 내 단일 리소스는 컬렉션명과 식별자 조합으로 표현합니다. (ex. `/users/{userId}`)

- 리소스명은 kebab-case를 사용합니다. (ex. `/chat-rooms`)

- 파라미터명은 camelCase를 사용합니다. (ex. `/problems/{problemId}`)

<br>

**리소스 중심 설계**

- 모든 엔드포인트는 최대한 리소스(명사)를 중심으로 설계합니다.

- 행위는 HTTP 요청 메서드로 표현합니다. (ex. `GET /problems` : 문제 목록 조회)

- 명사로만 표현하기 어려운 경우는 마지막에 동사(행위)를 사용합니다. (ex. `/login`)

<br>

**계층적 구조**

- 리소스 간 관계가 존재할 경우 경로로 계층 구조를 표현합니다. (ex. `/api/chat-rooms/{chatRoomId}/messages` : 채팅방의 메시지 목록)

<br>

**인증된 회원 리소스 조회**

- 인증된 회원이 자기 자신의 private 리소스를 조회할 때는 예외적으로 복수형이 아닌 `/user` 사용해 표현합니다. (ex. `/user/report`)

- `/users/{userId}` 방식은 임의 사용자의 리소스를 조회할 수 있습니다. 따라서 서버가 권한 검증을 추가로 진행해야 합니다.

- 토큰을 이용해 사용자를 식별하고 있습니다. 클라이언트가 식별자를 별도로 관리하면 복잡성이 증가합니다.

- [참고 자료 - Github API](https://docs.github.com/ko/rest/users/users?apiVersion=2022-11-28#get-the-authenticated-user)

---

## HTTP 요청 메서드

| 메서드     | 목적                    |
| ---------- | ----------------------- |
| **GET**    | 리소스 조회             |
| **POST**   | 리소스 생성 또는 처리   |
| **PUT**    | 리소스 전체 변경 (대체) |
| **PATCH**  | 리소스 부분 변경        |
| **DELETE** | 리소스 삭제             |

- **리소스 수정 시 PUT vs. PATCH 선택 기준**

  리소스의 일부만 변경할 경우 PATCH를 사용하고, 리소스 전체를 변경할 경우 PUT을 사용합니다.

  이때 PATCH는 JSON Merge Patch(RFC 7396) 방식으로 부분 업데이트를 수행하며, 필드는 값 설정 기준으로 멱등성을 보장합니다.

  - ex. 회원 프로필 수정 API (`PATCH /user/profile`)

    회원이라는 리소스 중 프로필만 변경한다는 의미에서 PATCH를 사용했습니다.

---

## HTTP 상태 코드

| 상태 코드                 | 의미                       | 사용 기준                                         | 사용 사례                            |
| ------------------------- | -------------------------- | ------------------------------------------------- | ------------------------------------ |
| 200 OK                    | 요청 성공 (응답 본문 있음) |                                                   | 프로필 조회                          |
| 201 Created               | 리소스 생성 성공           |                                                   | 채팅방 생성                          |
| 204 No Content            | 요청 성공 (응답 본문 없음) |                                                   | 회원 탈퇴                            |
| 400 Bad Request           | 잘못된 요청                | 요청이 문법적으로 잘못되거나 형식에 오류가 존재함 | JSON 파싱 에러, 필드 타입 오류       |
| 401 Unauthorized          | 인증 실패                  | 인증 실패 또는 미제공                             | 만료된 토큰, 잘못된 credential       |
| 403 Forbidden             | 권한 없음                  | 인증은 되었지만 권한이 없음                       | 권한 없는 리소스 접근                |
| 404 Not Found             | 리소스 없음                | 요청한 리소스가 없음                              | 잘못된 리소스 ID, 삭제된 리소스 조회 |
| 409 Conflict              | 리소스 충돌/중복           | 리소스 상태가 충돌함                              | 닉네임 중복                          |
| 500 Internal Server Error | 서버 오류                  | 서버에서 요청을 처리하지 못함                     | NPE 발생, DB 연결 오류               |

---

## 요청 / 응답 포맷

- 요청 및 응답 본문의 포맷을 모두 JSON 형식으로 통일합니다.

- JSON 내 모든 속성명은 camelCase로 통일합니다.

- 응답 본문의 일관성을 유지하기 위해 커스텀 포맷을 사용합니다.

### 성공 응답

```json
{
  "code": "SUCCESS",
  "message": "요청이 성공했습니다.",
  "data": {}
}
```

### 에러 응답

```json
{
  "code": "CUSTOM_ERROR_CODE",
  "message": "CUSTOM_ERROR MESSAGE",
  "data": null
}
```

- 에러 코드 및 에러 메시지는 각 에러의 종류를 명확히 식별하기 위해 사용합니다.

---

## Query Parameter / Path Variable

**Query Parameter**

- 검색, 필터, 정렬, 페이지네이션 등 컬렉션 리소스를 다양한 조건으로 조회하기 위해 사용합니다. (ex. `/api/problems/search?query={검색어}&level={난이도}&cursor={위치}&limit={개수}`)

<br>

**Path Variable**

- 특정 리소스를 유일하게 식별하기 위해 사용합니다. (ex. `/users/{userId}`)

---

## 페이지네이션

- 대량의 데이터 조회가 필요한 경우 성능 및 사용성을 높이기 위해 데이터를 일정 단위로 나누어 조회합니다.

- 성능 안정성 및 일관성을 위해 커서 기반 페이지네이션을 사용합니다.

  - 오프셋 방식과 달리 데이터 수가 늘어나도 건너뛰기 비용이 발생하지 않습니다.

  - 조회 도중 데이터 추가/삭제가 발생해도 중복 또는 누락 없이 일관된 결과를 제공합니다.

  - 정렬 기준에 의존하는 UI(Infinite scroll 등)에서 안정적인 동작을 보장합니다.
