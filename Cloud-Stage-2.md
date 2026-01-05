## **2단계: CI(지속적 통합) 파이프라인 구축 설계**
---

## 1. CI 도입 개요

### 1.1 CI 도입 배경

현재 코독 서비스는 다음과 같은 구조를 가진다.

- 프론트엔드: React
- 백엔드: Spring Boot
- AI 서버: FastAPI (RunPod GPU 기반)

여러 파트가 동시에 개발되는 과정에서 다음과 같은 문제가 발생할 수 있다.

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

---

## 2. CI 도구 선택 및 도입 필요성

### 2.1 후보 도구 비교

비용!!도 알아봐야되는디~

| 도구 | 장점 | 단점 |
|-----|------|------|
| GitHub Actions | GitHub 저장소와 기본 연동, 설정 간단, 러닝커브 낮음, 커뮤니티 활발 | 고급 파이프라인 제어는 상대적으로 제한적 |
| GitLab CI | GitLab과 완전 통합, 브랜치 조건 처리 강력 | GitLab 미사용 시 도입 부담 |
| Jenkins | 자유도와 확장성 최고 | 자체 서버 관리 필요, 설정 복잡 |

---

### 2.2 최종 도구 선정

**최종 선정 도구: GitHub Actions**

**선정 이유**

- GitHub 기반 저장소 사용 중으로 즉시 CI 구성 가능
- YAML 기반 설정으로 러닝커브가 낮음
- React, Spring Boot, FastAPI 등 다양한 런타임 환경 지원
- Pull Request 중심 개발 흐름과 자연스럽게 연계 가능
- CI 결과를 GitHub UI에서 즉시 확인 가능

---

## 3. CI 파이프라인 설계 및 명세

### 3.1 CI 파이프라인 개요

#### 3.1.1 서비스별 빌드 / 테스트 도구

| 단계 | 프론트엔드 (React) | 백엔드 (Spring Boot) | AI 서버 (FastAPI) |
|----|------------------|----------------------|------------------|
| 빌드 | npm run build | ./gradlew build | poetry build |
| 테스트 | Jest | JUnit, Mockito | pytest |
| 정적 분석 | ESLint | Checkstyle | flake8 |
| 산출물 | build/ | build/libs/*.jar | wheel 파일 |

---

### 3.1.2 CI 파이프라인 다이어그램
사진 넣어야됨 ㄷㄷ
어떻게 할지 고민..
````
Local
 ├─ feature/*  → CI 거의 안 함 (빠른 개발)
 ├─ hotfix/*   → 최소 CI 후 바로 prod로
 ↓
Develop IAM
 ├─ dev        → Lint / Test / Coverage / Notification
 ↓
Production IAM
 └─ main       → 최종 빌드 + 배포 트리거
````

````
Local
 ├─ feature/*
 │   └─ CI 거의 안 함 (빠른 개발)
 │       └─ ❌ Discord 알림 없음 (소음 방지)
 │
 ├─ hotfix/*
 │   └─ 최소 CI 실행
 │       ├─ 실패 ❌ → 🚨 Discord 알림 (긴급)
 │       └─ 성공 ✅ → (선택) Discord 알림
 │
 ▼
Develop IAM
 ├─ dev
 │   └─ CI 실행
 │       ├─ Lint
 │       ├─ Test
 │       ├─ Coverage
 │       └─ 결과
 │           ├─ 실패 ❌ → 🔔 Discord 알림
 │           └─ 성공 ✅ → 🔔 Discord 알림 (선택)
 │
 ▼
Production IAM
 └─ main
     └─ 최종 CI 실행
         ├─ Build
         ├─ Artifact 생성
         └─ 결과
             ├─ 실패 ❌ → 🚨 Discord 알림 (필수)
             └─ 성공 ✅ → 🎉 배포 준비 완료 알림
````
---

## 3.2 브랜치 전략 및 CI 트리거 정책

### 3.2.1 feature/* 브랜치

- 개별 기능 개발용 브랜치
- **CI 자동 실행 ❌ (속도 우선, 개발 자유도 확보)**
- 개발자가 로컬에서 아래 항목을 최소 점검
  - 프론트: `npm test`, `npm run lint`
  - 백엔드: `./gradlew test`
  - AI: `pytest`, `flake8`

---

### 3.2.2 dev 브랜치

- **feature → dev Pull Request 생성 시 CI 자동 실행**
- dev는 “통합 검증” 브랜치로 운용
- 실행 항목
  - FE/BE/AI 빌드
  - 단위 테스트
  - 정적 분석(Lint/Checkstyle/flake8)
- **CI 실패 시 PR 병합 불가**(Required Status Check)

---

### 3.2.3 main 브랜치

- dev에서 검증된 코드만 main으로 머지
- main은 “배포 후보” 브랜치
- 실행 항목
  - 최종 빌드 + 산출물 생성
  - CD 파이프라인 트리거 지점

---

## 3.3 서비스별 CI 구성

### 3.3.1 프론트엔드 CI (React)

- checkout
- Node 세팅
- 의존성 설치: `npm ci`
- 테스트: `npm test`
- 정적 분석: `npm run lint`
- 빌드: `npm run build`
- 산출물(artifact) 업로드: `build/`

---

### 3.3.2 백엔드 CI (Spring Boot)

- checkout
- Java 세팅
- 빌드: `./gradlew build`
- 테스트: `./gradlew test`
- 정적 분석: `./gradlew checkstyleMain` (또는 `check`)
- 산출물(artifact) 업로드: `build/libs/*.jar`

---

### 3.3.3 AI 서버 CI (FastAPI)

- checkout
- Python 세팅
- 의존성 설치: `poetry install`
- 테스트: `pytest`
- 정적 분석: `flake8`
- 빌드: `poetry build` (wheel 생성)
- 산출물(artifact) 업로드: `dist/*.whl`

---

## 4. CI 결과 활용 방안

### 4.1 실패 시 알림

이거 좀 다시 생각해봐야함
- **CI 실패 시 Pull Request 자동 차단**
  - GitHub Required checks 설정
- GitHub 기본 알림(이메일/앱 알림)
