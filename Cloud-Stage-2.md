## **2단계: CI(지속적 통합) 파이프라인 구축 설계**
---

## 1. CI 도입 개요

### 1.1 CI 도입 배경

현재 코독 서비스는 다음과 같은 구조를 가진다.

- 프론트엔드: React
- 백엔드: Spring Boot
- AI 서버: FastAPI (RunPod GPU 기반)

여러 파트가 서로 다른 기술 스택으로 동시에 개발/변경되는 과정에서 다음과 같은 문제가 발생할 수 있다.

- 코드 병합 이후에야 빌드 오류가 발견되는 문제
- 프론트/백엔드/AI 간 API 변경 사항이 늦게 공유되어 발생하는 연동 오류
- 테스트 누락으로 인한 기능 불안정성
- 수작업 배포 이전에 코드 품질을 사전에 검증하기 어려움

이러한 문제를 사전에 방지하고, **안정적인 코드 통합과 자동화된 검증 흐름**을 만들기 위해 CI 도입이 필수적이라고 판단하였다.

---

### 1.2 기대 효과

CI 도입을 통해 다음과 같은 효과를 기대한다.

- 자동 빌드 및 테스트를 통해 통합 오류를 사전에 발견
- 코드 스타일 및 정적 분석을 통한 일관된 코드 품질 유지
- Pull Request 단위의 자동 검증으로 리뷰 효율 향상
- 서비스별 빌드 산출물 관리 자동화
- 향후 CD(지속적 배포)로 확장 가능한 기반 확보

> **코독**은 학습 흐름의 중단이 사용자 경험에 직접적인 영향을 주는 서비스로, <br>
> CI 단계에서의 테스트 및 정적 분석을 통해 <br>
> 기능 오류가 운영 단계로 유입되는 것을 사전에 차단하는 것을 목표로 한다.

---

## 2. CI 도구 선택 및 필요성

### 2.1 후보 도구 비교

| 도구 | 장점 | 단점 | 비용 |
|-----|------|------|------|
| GitHub Actions | GitHub 저장소와 기본 연동, 설정 간단, 러닝커브 낮음, 커뮤니티 및 예제 풍부 | 대규모 파이프라인 제어는 Jenkins 대비 제한적 | Public Repo 무료, Private Repo 월 2,000분 무료 제공 → 초기 비용은 없음 |
| GitLab CI | GitLab과 완전 통합, 브랜치/환경별 파이프라인 제어 우수 | GitLab 미사용 시 도입 비용 및 이전 부담 | Free 플랜 제한 존재 |
| Jenkins | 플러그인 기반 확장성, 복잡한 파이프라인 구성 가능 | 서버 구축/운영 필요, 유지보수 부담 큼 | 서버 비용/운영 인력 비용 발생 |

---

### 2.2 최종 도구 선정

**최종 선정 도구: GitHub Actions**

**선정 이유**

- GitHub 기반 저장소를 사용 중이므로 추가 도구 도입 없이 즉시 CI 구성 가능
- YAML 기반 설정으로 러닝커브가 낮고 빠른 실험 및 수정이 가능
- React, Spring Boot, FastAPI 등 다양한 런타임 환경을 공식적으로 지원
- Pull Request 중심 개발 흐름과 자연스럽게 연계 가능
- CI 결과를 GitHub UI에서 즉시 확인 가능하여 팀 커뮤니케이션 비용 감소

> 코독 서비스는 GitHub 기반 협업과 초기 비용 최소화가 중요하므로, <br>
> 별도 인프라 운영이 필요 없는 GitHub Actions가 가장 적합하다고 판단하였다.

---

## 3. CI 파이프라인 설계 및 명세

### 3.1 CI 파이프라인 개요
코독 서비스의 CI 파이프라인은 빌드 → 테스트 → 정적 분석 → 산출물 저장의 단계로 구성되며, <br>
각 서비스(프론트엔드 / 백엔드 / AI 서버)의 특성에 맞게 개별 파이프라인으로 분리하여 설계하였다.

#### 3.1.1 서비스별 빌드/테스트 도구

### ### (수정중)
| 단계 | 프론트엔드 (React) | 백엔드 (Spring Boot) | AI 서버 (FastAPI) |
|----|------------------|----------------------|------------------|
| 빌드 | npm run build | ./gradlew build | poetry build |
| 테스트 | Jest | JUnit, Mockito | pytest |
| 정적 분석 | ESLint | Checkstyle | flake8 |
| 산출물 | build/ | build/libs/*.jar | wheel 파일 |

---

### 3.1.2 CI 파이프라인 다이어그램
### (회의중)

### 3.1.3 테스트 성공 기준 및 품질 게이트 (회의중)

CI 파이프라인에서 모든 테스트 단계는 아래 기준을 충족해야 성공으로 판단한다.

- 단위 테스트 전체 통과 (fail 발생 시 CI 실패)
- 정적 분석 도구에서 Error 레벨 이슈 0건 유지
-  테스트 커버리지는 서비스 특성에 따라 점진적으로 확대하며, <br>
초기 목표는 핵심 비즈니스 로직 기준 70% 이상을 목표로 한다.

해당 기준을 충족하지 못할 경우 GitHub Required Status Check에 의해
Pull Request 병합이 차단된다.


---

## 3.2 브랜치 전략 및 CI 트리거 정책

### 3.2.1 feature/* 브랜치

- 개별 기능 개발용 브랜치
- CI 자동 실행 아님
- 빠른 개발을 위해 CI 비용 최소화
- 개발자가 로컬에서 아래 항목을 최소 검증 수행
  - 프론트: `npm test`, `npm run lint`
  - 백엔드: `./gradlew test`
  - AI: `pytest`, `flake8`

---

### 3.2.2 dev 브랜치

- **feature → dev Pull Request 생성 시 CI 자동 실행**
- dev는 통합 검증 브랜치
- 실행 항목
  - 서비스별(FE/BE/AI) 빌드
  - 단위 테스트
  - 정적 분석(Lint/Checkstyle/flake8)
- CI 실패 시 PR 병합 불가 -> GitHub Required Status Check 적용

---

### 3.2.3 main 브랜치

- dev에서 검증된 코드만 main으로 머지
- main은 운영 배포 후보 브랜치
- CI 자동 실행
- 실행 항목
  - 최종 빌드 + 산출물 생성 및 저장
  - CD 파이프라인 트리거 지점으로 활용 가능
  
---

### 3.2.4 hotfix 브랜치 (회의중)

운영 환경(main)에서 긴급 장애 또는 치명적인 버그 발생 시, <br>
신속한 수정 및 배포를 위해 hotfix 브랜치를 운영한다.

- 브랜치 생성 기준
  - main 브랜치 기준으로 분기
  - 브랜치명 규칙: `hotfix/<이슈번호>-<설명>`

- 병합 정책
  - CI 성공 시에만 main 브랜치 병합 가능
  - main 병합 후 dev 브랜치에도 동일 수정 사항 반영

---

### 3.2.5 Git Convention (회의중)

CI 파이프라인의 일관성과 Pull Request 기반 검증 흐름을 명확히 하기 위해 <br>
다음과 같은 Git 컨벤션을 간략히 적용한다.

- 브랜치 네이밍
  - `feature/<이슈번호>-설명`
  - `hotfix/<이슈번호>-설명`

- 커밋 메시지 규칙
  - 형식: `[<type>] #<이슈번호> <설명>`
  - 예시: `[fix] #52 로그인 오류 수정`

- Pull Request 규칙
  - PR 단위로 CI 자동 실행
  - CI 실패 시 병합 불가 (Required Status Check)
  - PR 제목은 작업 내용을 명확히 드러내도록 작성

해당 규칙을 통해 CI 결과 추적성과 코드 변경 이력을 명확히 관리한다.

---

## 3.3 서비스별 CI 구성 (회의중)

### 3.3.1 프론트엔드 CI (React)

- actions/checkout
- Node 세팅
- 의존성 설치: `npm ci`
- 테스트: `npm test`
- 정적 분석: `npm run lint`
- 빌드: `npm run build`
- 산출물(artifact) 업로드: `build/`

---

### 3.3.2 백엔드 CI (Spring Boot)

- actions/checkout
- Java 세팅
- 빌드: `./gradlew build`
- 테스트: `./gradlew test`
- 정적 분석: `./gradlew checkstyleMain` (또는 `check`)
- 산출물(artifact) 업로드: `build/libs/*.jar`

---

### 3.3.3 AI 서버 CI (FastAPI)

- actions/checkout
- Python 세팅
- 의존성 설치: `poetry install`
- 테스트: `pytest`
- 정적 분석: `flake8`
- 빌드: `poetry build` (wheel 생성)
- 산출물(artifact) 업로드: `dist/*.whl`

---

### 3.4 CI 설정 파일 구조

CI 파이프라인은 GitHub Actions 기반으로 구성되며, <br>
각 서비스별로 워크플로우 파일을 분리하여 관리한다.

- .github/workflows/frontend-ci.yml  
  → 프론트엔드(React) 빌드, 테스트, 정적 분석 파이프라인

- .github/workflows/backend-ci.yml  
  → 백엔드(Spring Boot) 빌드, 테스트, 정적 분석 파이프라인

- .github/workflows/ai-ci.yml  
  → AI 서버(FastAPI) 테스트, 정적 분석 및 패키징 파이프라인

각 워크플로우는 다음과 같은 공통 구조를 가진다.

- 트리거 조건: pull_request (dev), push (main)
- 환경 설정: 런타임(Node / Java / Python) 세팅
- 빌드 및 테스트 단계
- 산출물 업로드 (GitHub Actions artifact)

---

## 4. CI 결과 활용 방안

### 4.1 실패 시 알림 및 제어

CI 실패 시 다음과 같은 방식으로 결과를 활용한다.

- Pull Request 병합 차단
  - GitHub Required Status Check 설정을 통해 CI 실패 시 dev / main 브랜치 병합 불가
- 즉각적인 피드백 제공
  - GitHub Actions 결과를 PR 화면에서 바로 확인 가능
- 기본 알림 활용
  - GitHub 이메일 및 앱 알림을 통해 실패 상황 공유
  - Discord 연동으로 팀 실시간 알림 가능
