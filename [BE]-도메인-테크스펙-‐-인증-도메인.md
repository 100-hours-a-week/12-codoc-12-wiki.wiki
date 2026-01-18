# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자에게 간편한 로그인 수단 (카카오 소셜 로그인)을 제공하고 악의적인 접근을 차단합니다.
- **문제 정의 (Problem):**
    - 자체 회원가입(아이디/비밀번) 방식은 입력 단계가 많아 이탈률이 높고, 비밀번호 관리(재사용/유출)로 인해 계정 탈취 위험이 존재한다.
- **가설 (Hypothesis):** 카카오 소셜 로그인을 도입하면 회원가입/로그인 단계가 단순화되어 로그인 완료율이 증가하고 이탈률이 감소할 것이다.
- **관련 자료:**
  - [화면 설계서 및 기능 정의서](https://www.figma.com/design/TORr8kJXXyWTpxlLbII0hv/12-team-%EC%BD%94%EB%8F%85?node-id=7223-21707&p=f&t=AX8CNEJf2bDBt00v-0)

# **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용:**

- **Access Token 즉시 무효화:** redis를 활용한 Access Token 즉시 무효화를 통해 보안성을 더 강화할 수 있으나 회원의 민감 정보를 다루지 않는 서비스 특성상 운영 단순성을 저하시키고 적용할 정도로 중요한 기능이 아니라 판단했습니다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **데이터베이스 스키마 (ERD)**

https://www.erdcloud.com/d/Nf7vn8YzZtsCQNvgZ

- 주문 관련 주요 테이블 및 관계를 정의합니다.
- **주요 테이블:**
    - `user`: 회원 정보 (회원 ID)
    - `refresh_token`: 리프레시 토큰 (값, 기한)
    - `social_login`: 소셜 로그인 정보 (제공 플랫폼, 인증 정보)

## **API 명세 (API Specifications)**

- **목차:**
    - 카카오 로그인 API - v1
        - Spring Security와의 연동 및 인증 로직 필요
    - 로그아웃 API - v1
    - 토큰 재발급 API - v1 , v2
        - v2에 RT rotation 적용

---

### **카카오 로그인 API**

- **API 명세:**
    - `GET kakao/authorize`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A3:A12)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A3:A12)
- **구현 상세 :**
    - 서버가 카카오 Authorization URL을 생성해서 **302 Redirect**
    - `state` (CSRF 방어용): 서버에서 난수 생성 후
        - 서명된 쿠키로 저장해두고 콜백에서 검증
- **API 명세:**
    - `GET kakao/callback`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A3:A12)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A3:A12)
- **구현 상세 :**
    - 카카오가 리다이렉트로 넘긴 쿼리 파라미터 처리
        - 성공: `code`, `state`
        - 실패: `error`, `error_description`, `state`
    - 처리 순서
        1. `state` 검증 (없거나 불일치면 401/400)
        2. `error`가 있으면 로그인 실패 처리 (프론트 로그인 페이지로 실패 사유 전달 or 에러 응답)
        3. `code`로 카카오 토큰 API 호출 → Kakao Access Token 획득
        4. Kakao Access Token으로 사용자 정보 API 호출 → 카카오 고유 사용자 식별자(provider_user_id) 확보
        5. DB 조회/가입 처리 (트랜잭션 권장)
            - `social_login`에서 `(provider=KAKAO, provider_user_id)`로 조회
            - 있으면: 해당 `user_id`로 로그인
            - 없으면: 회원가입 플로우
                - `user` 생성 (닉네임 랜덤 15자, avatar=null, status= ONBOARDING)
                - `social_login` 생성, 연결
        6. 토큰 발급
            - Access Token(JWT): 짧은 TTL
            - Refresh Token(JWT): 긴 TTL
        7. `refresh_token` 저장
            - `user_id`, `token_value`, `expires_at`
            - `token_value` 의 경우 원문 저장 대신 hash 저장
        8. 응답 방식 결정(둘 중 하나로 고정)
            - Refresh Token은 HttpOnly/Secure 쿠키로 내려주고, Access Token은 응답 body로 전달
        9. 최종 응답
            - 메인페이지로 리다이렉트
            - 최초 가입 (status = ONBOARDONG) 이라면 초기 설문 조사 페이지로 리다이렉트
- Spring Security 연동
    - permitAll: `/kakao/authorize`, `/kakao/callback`
    - `OncePerRequestFilter`로 Access Token 검증하여 SecurityContext 구성

### **로그아웃 API**

- **API 명세:**
    - `POST logout`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A13:A15)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A13:A15)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - `SecurityContext`에서 `userId` 확보
    - 클라이언트가 보낸 Refresh Token 쿠키에서 추출
    - `refresh_token` 테이블에서 해당 토큰(또는 해시)을 찾아 삭제
        - “현재 디바이스만 로그아웃”이면 해당 토큰만 폐기
        - “전체 로그아웃(모든 기기)” 옵션이 있으면 `user_id`의 모든 refresh_token 폐기 (v4)

### **토큰 재발급 API**

- **API 명세:**
    - `POST refresh`
    - [[API 문서 링크](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A16:A18)](https://docs.google.com/spreadsheets/d/1iCmQQd4lpe81m5kPY0RPuwOUTCSyh6TYrOkkQbRa0DI/edit?pli=1&gid=1899921009#gid=1899921009&range=A16:A18)
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - Refresh Token 추출(쿠키)
    - Refresh Token 검증
    - `refresh_token` 테이블에서 존재 여부 + 만료 여부 확인
    - 이상 없으면 새 Access Token 발급
    - 응답으로 Access Token 전달
    - 슬라이딩 만료: 호출할 때마다 expires 연장
- **v2 추가 사항 (RT Rotation)**
    - ****Refresh Token도 같이 재발급
    - DB 원자적 갱신 (추후 redis로 이관)
        - 기존 토큰 `revoked_at` 기록 + `replaced_by`에 새 토큰 식별자 연결
        - 새 토큰 row insert
    - 응답
        - 새 RT는 쿠키로 갱신(Set-Cookie)
        - 새 AT는 body로 전달