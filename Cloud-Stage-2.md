# 2. CI(지속적 통합) 파이프라인 구축 설계

## 1. CI 도입 배경

### 1.1 현재 서비스 및 개발 환경
현재 codoc(코독) 서비스는 다음과 같은 구조를 가진다.

- 단일 EC2 인스턴스(1단계 Big Bang 운영): `Nginx + React 정적 파일 + Spring Boot API + MySQL + FastAPI(AI 서비스)`

배포는 자동화된 파이프라인 없이, 담당자가 직접 SSH 접속 후 아래 과정을 순차적으로 수동 수행한다.

| 단계 | 수동 수행 작업 | 대표 리스크 |
|---|---|---|
| FE 배포 | 빌드 → 정적 파일 교체 → Nginx 반영 | 파일 누락/경로 오류 |
| BE 배포 | 빌드 → 프로세스 재기동 | 재기동 중 API 중단 |
| AI 반영 | 서버 재시작 또는 코드 반영 | AI 기능 동시 중단 |
| 검증 | 브라우저/수동 API 호출 | 누락/편차 발생 |

> 결론적으로, MVP 단계에서는 빠른 배포가 가능하지만 <br>
> **“재현 가능한 검증 체계”**가 부재하여 변경이 누적될수록 운영 리스크가 증가한다.

---

### 1.2 기존 배포·검증 방식의 문제점

#### 인프라 안정성 리스크
- Spring Boot 재기동 시 API 전체 중단
- AI 서비스 재시작 시 AI 기능(챗봇/요약 등) 동시 중단
- 배포 시점의 메모리 피크/응답 지연 가능

#### 운영 관측성 및 변경 신뢰성 부족
- 배포 성공 여부를 정량적으로 검증할 기준/수단 부재
- 장애 발생 시 원인 추적이 로그 확인에 의존
- 즉각적인 롤백을 위한 아티팩트/버전 관리 체계 부재

#### 사전 품질 게이트 부재
- PR 병합 전 자동 테스트/정적 분석 부재
- 코드 스타일/품질 기준이 개인 판단에 의존

#### 운영 효율 및 인적 리소스 비효율
- 반복적인 빌드·배포 작업으로 피로 누적
- 배포 담당자 의존성 증가
- 실수(명령어 오타, 순서 오류)로 인한 장애 가능성

**문제 요약(원인-영향 정리)**

| 문제 영역 | 핵심 원인 | 운영 영향 |
|---|---|---|
| 안정성 | 운영 서버에서 재기동/작업 집중 | 배포 중 다운타임/성능 저하 |
| 신뢰성 | 표준 검증/기록 부재 | 배포 성공 여부 판단 어려움 |
| 품질 | 자동 테스트/정적 분석 부재 | 회귀/컨벤션 이탈 유입 |
| 효율 | 수동 절차 의존 | 반복 비용 증가, 개인 의존 |

---

## 2. CI 도입 목표 및 기대 효과

CI 도입은 “자동화” 자체가 목적이 아니라, **운영 서버와 분리된 Runner에서 표준 검증을 수행**하여
**병합 전 품질 게이트를 강제**하고 **변경 신뢰성을 확보**하는 것을 목표로 한다.

### 2.1 문제 해결 관점

| 항목 | CI 도입 전 | CI 도입 후(목표) |
|---|---|---|
| 머지 전 오류 차단 | 로컬/수동 검증에 의존 | PR에서 빌드/테스트/정적분석 자동 실행 |
| 피드백 속도 | 이슈 발견 시점이 늦음 | PR 단위로 즉시 실패 피드백 |
| 휴먼 에러 | 명령/순서 실수 가능 | 표준 YAML로 절차 고정(재현성 확보) |

### 2.2 서비스 운영 관점

| 항목 | CI 도입 전 | CI 도입 후(목표) |
|---|---|---|
| 운영 서버 가용성 | 배포 시점에 작업 집중 | Runner에서 검증 수행(운영 부담 감소) |
| 변경 신뢰성 | “성공/실패” 근거 부족 | 로그/결과 히스토리로 정량 관리 |
| 롤백 준비 | 아티팩트/버전 체계 불명확 | main 기준 아티팩트 보관 + 태깅 기반 복원 |

### 2.3 개발 문화 및 협업

- “돌아가면 OK” → “검증 통과 후 병합”
- 리뷰는 포맷/스타일이 아니라 **설계·로직·도메인**에 집중
- 신규 인원은 문서+파이프라인을 통해 빠르게 동일한 품질 기준을 학습

---

## 3. CI 도구 비교 및 선택

### 3.1 평가 기준
- **비용 효율성(초기 단계 적합성)**  
  MVP 단계에서 추가 고정비/운영비 없이 무료 티어 범위 내 운영 가능 여부
- **협업/학습 비용**  
  GitHub PR 기반 개발 흐름과의 자연스러운 통합, YAML 구성 난이도/레퍼런스
- **인프라 요구사항(별도 서버 필요 여부)**  
  CI 서버 구축/보안/운영(업데이트/권한/장애 대응) 부담 유무

### 3.2 후보 도구 비교 (2026년 기준)

| 도구 | 비용 효율성(초기 단계) | 협업/학습 비용 | 인프라 요구사항 | 장점 | 단점 | 무료 티어 / 비용 구조 |
|---|---|---|---|---|---|---|
| **GitHub Actions** | **매우 우수** | **낮음** | **별도 서버 불필요** | GitHub 저장소와 기본 연동, 설정 간단, 러닝커브 낮음, 커뮤니티·예제 풍부 | 대규모 파이프라인 제어는 Jenkins 대비 제한 | **Public Repo: 무제한 무료** / **Private Repo: 월 2,000분 무료**, 초과분 사용량 기반 과금 |
| **GitLab CI** | 보통 | 보통 | 별도 서버 불필요 | GitLab과 완전 통합, 브랜치/환경별 파이프라인 제어 우수 | GitLab 미사용 시 도입/이전 부담 | **Free: 약 400분/월**, 초과 시 플랜/유료 minutes 필요 |
| **Jenkins** | 낮음 | 높음 | 별도 서버 필요 | 플러그인 기반 확장성, 복잡한 파이프라인 구성 가능 | 서버 구축·운영 필요, 유지보수 부담 큼 | 도구 자체는 무료이나 **서버 비용 + 운영 인력 비용** 발생 |
| **CircleCI** | 우수 | 보통 | 별도 서버 불필요 | 설정 비교적 간단, 클라우드형, 초기 무료 분량 큼 | 사용량 증가 시 비용 예측·관리 필요 | **Free: 약 6,000분/월**, 이후 크레딧(사용량) 기반 과금 |

#### 비용 관점 보충(실무 가정)
- 월간 CI 실행 시간이 **약 700~1,000분** 수준(소규모 팀, PR 중심)일 경우:
  - **GitHub Actions(Private)**: 무료 2,000분 내 → **추가 비용 없음**
  - **CircleCI**: 무료 6,000분 내 → **추가 비용 없음**
  - **GitLab CI**: 무료 400분 초과 가능 → **유료 전환 가능성 높음**
  - **Jenkins**: CI 분 자체는 무료이나 **EC2/VM 비용 + 운영·보안 관리 인력 비용**이 상시 발생

---

### 3.3 최종 도구: GitHub Actions

GitHub Actions는 본 프로젝트의 평가 기준을 가장 균형 있게 충족하는 도구로 판단하였다.

- **비용 효율성**  
  - Public 저장소: CI 실행 시간 무제한 무료  
  - Private 저장소: 월 2,000분 무료 제공으로 초기 단계 비용 0원 가능  
  → MVP 단계에서 비용 부담 없이 실험·운영 가능

- **협업/학습 비용 최소화**  
  - GitHub 기반 협업 구조와 즉시 통합  
  - YAML 기반 선언적 설정으로 문서화·유지보수 용이  
  - PR 중심 개발 흐름과 자연스럽게 연계되어 코드 리뷰·검증 프로세스 일관성 확보

- **인프라 요구사항 최소화**  
  - 별도 CI 서버 구축/운영 불필요  
  - 보안, 백업, 러너 관리 등 인프라 운영 부담 제거

> 따라서 codoc 프로젝트의 **초기 단계(비용 최소화, 빠른 도입, 낮은 운영 부담)**와 <br>
> 향후 **CD(지속적 배포) 확장 가능성**을 모두 고려할 때, <br>
> **GitHub Actions가 가장 현실적이고 효율적인 CI 도구**라고 결론내렸다.

---

## 4. CI 파이프라인 전체 설계 개요

### 4.1 브랜치 전략 연계
| 브랜치 | 역할 | 생성/병합 흐름 |
|---|---|---|
| feature/* | 기능 개발 단위 | feature/* → PR → develop |
| develop | 통합 검증 브랜치 | develop → PR → main |
| main | 릴리즈 기준 브랜치 | main push 시 산출물 생성(아티팩트) |
| hotfix/* | 긴급 수정(필요 시) | hotfix/* → PR → main (+ develop 반영) |

커밋 컨벤션
- `feat:` 기능
- `fix:` 버그 수정
- `chore:` 설정/빌드/문서
- `refactor:` 리팩토링(동작 변경 없음 또는 최소화)

### 4.2 트리거 전략
| 트리거 | 대상 브랜치 | 목적 |
|---|---|---|
| pull_request | to develop / main | 병합 전 사전 검증(품질 게이트) |
| push | main | 릴리즈 기준 산출물 생성 + 이력 보관 |

> **운영 서버에서 빌드하지 않는다.** 검증은 Runner에서 수행한다

### 4.3 단계 요약
1) Checkout → 2) 런타임 세팅 → 3) 의존성 설치/캐시 → 4) 빌드 → 5) 테스트 →  
6) 정적 분석(포맷/보안/의존성 포함) → 7) (main) 아티팩트 업로드
| 단계 | 목적 | 주요 작업 |
|---|---|---|
| Checkout | 소스 확보 | actions/checkout |
| Runtime setup | 빌드 환경 통일 | Java/Node/Python 설정 |
| Dependency install + Cache | 시간 최적화 | Gradle/npm/pip 캐시 |
| Build | 컴파일/빌드 검증 | gradle build / npm build |
| Test | 회귀 차단 | JUnit/Jest/pytest |
| Static Analysis | 품질/보안/의존성 | lint/format/audit(High+) |
| Artifact(조건부) | 이력/롤백 준비 | main에서만 업로드 |

---

## 5. 브랜치별 CI 파이프라인 설계

> 모든 브랜치 동일 CI를 피하고 **역할별 차등 검증**으로 속도/품질 균형을 맞춘다.

### 5.1 Feature 브랜치
- 트리거: `pull_request`(to `develop`)
- 목표: 빠른 피드백(수 분 내), 변경 범위 중심 검증
- 정책: Required checks 실패 시 병합 차단

| 검증 범주 | 수행 내용 | 실패 시 처리 |
|---|---|---|
| Build | FE/BE/AI 해당 영역 빌드 확인 | PR merge 차단 |
| Test | 단위 테스트(가능한 범위) | PR merge 차단 |
| Static | lint/format, dependency audit(High+) | PR merge 차단 |

### 5.2 Develop 브랜치
- 트리거: `pull_request`(to `develop`)  
- 목표: 통합 전 검증의 표준화(품질 게이트 강화)
- 정책: develop 병합은 “검증 통과”를 전제

| 검증 범주 | 수행 내용 | 비고 |
|---|---|---|
| Build/Test | 서비스별 빌드 + 단위 테스트 | 기본 필수 |
| Static | 린트/포맷/의존성 취약점 검사 | High 이상 실패 |
| 선택(추후) | SonarCloud/커버리지 | 파이프라인 안정화 후 도입 |

### 5.3 Hotfix 브랜치
- 트리거: `pull_request`(to `main`)
- 목표: 운영 영향 최소화(핵심 경로 보호)
- 정책: 최소 검증이지만 **운영 반영 전 필수 통과**

| 검증 범주 | 수행 내용(최소) |
|---|---|
| Build | 운영 빌드 성공 여부 |
| Test | 핵심 테스트(스모크/크리티컬) |
| Static | lint + 보안(High) |

### 5.4 Main 브랜치
- 트리거: `push(main)` + `pull_request(to main)`
- 목표: 릴리즈 기준 검증 + 산출물 보관
- 정책: 아티팩트는 main에서만 생성/업로드

| 산출물 | 생성 위치 | 보관 목적 |
|---|---|---|
| backend JAR | main push | 롤백/이력 |
| frontend build 결과 | main push | 배포 패키지/검증 |
| ai wheel(선택) | main push | 배포 패키지/이력 |

---

## 6. CI 파이프라인 YAML 구조 설계 및 구현

### 6.1 실행 전략
- PR에서만 검증 강제(`develop/main`)
- `paths`로 변경 서비스만 실행
- `main`에서만 산출물 업로드

### 6.2 설계 원칙
| 원칙 | 적용 이유 |
|---|---|
| 워크플로우 분리(서비스 단위) | 변경된 영역만 실행하여 시간/비용 절감 |
| 명시성 우선(초기 단계) | 유지보수/온보딩 비용 감소 |
| 캐시 적극 활용 | 의존성 설치가 병목이므로 최우선 최적화 |
| 보안/의존성 검증 포함 | 단순 lint를 넘어 품질 기준을 팀 규칙으로 고정 |

워크플로우 파일 구조
- `.github/workflows/backend-ci.yml`
- `.github/workflows/frontend-ci.yml`
- `.github/workflows/ai-ci.yml`

### 6.3 YAML 예시
> 아래 예시는 “구조/원칙”을 보여주기 위한 템플릿이며, 실제 경로/명령은 레포 구조에 맞게 조정한다.

#### 6.3.1 backend-ci.yml (Spring Boot / **Java 21**)

```#### 6.3.1 backend-ci.yml (Spring Boot / Java 21)

```yaml
name: backend-ci

on:
  pull_request:
    branches: [develop, main]
    paths:
      - "backend/**"
      - ".github/workflows/backend-ci.yml"
  push:
    branches: [main]
    paths:
      - "backend/**"
      - ".github/workflows/backend-ci.yml"

permissions:
  contents: read

jobs:
  build-test-static:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"
          cache: gradle

      - name: Build
        run: ./gradlew clean build --no-daemon

      - name: Unit Tests
        run: ./gradlew test --no-daemon

      - name: Static Analysis (check)
        run: ./gradlew check --no-daemon

      # (선택) 의존성 취약점 검사: 팀 정책에 따라 실패 기준 조정
      - name: Dependency Vulnerability Scan (optional)
        run: ./gradlew dependencyCheckAnalyze || true

      - name: Upload Artifact (JAR) - main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar
          path: backend/build/libs/*.jar
          retention-days: 14
```

#### 6.3.2 frontend-ci.yml (Node / 정적 분석 확장)
```

name: frontend-ci

on:
  pull_request:
    branches: [develop, main]
    paths:
      - "frontend/**"
      - ".github/workflows/frontend-ci.yml"
  push:
    branches: [main]
    paths:
      - "frontend/**"
      - ".github/workflows/frontend-ci.yml"

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node (LTS)
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json

      - name: Install
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Format Check
        run: npm run format:check

      - name: Dependency Audit (High+)
        run: npm audit --audit-level=high

      - name: Test
        run: npm test --if-present

      - name: Build
        run: npm run build

      - name: Upload Artifact - main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build
          path: |
            frontend/build
            frontend/.next
          retention-days: 7

```

#### 6.3.3 ai-ci.yml (FastAPI / Python, 무거운 모델 분리)

```
name: ai-ci

on:
  pull_request:
    branches: [develop, main]
    paths:
      - "ai/**"
      - ".github/workflows/ai-ci.yml"
  push:
    branches: [main]
    paths:
      - "ai/**"
      - ".github/workflows/ai-ci.yml"

permissions:
  contents: read

jobs:
  lint-test-audit:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ai

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"

      - name: Install
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Lint (ruff/flake8)
        run: |
          ruff check . || flake8 .

      - name: Dependency Audit (pip-audit)
        run: |
          pip install pip-audit
          pip-audit -l

      - name: Test
        run: pytest -q

      # 모델/가중치 빌드는 CI에서 제외(원칙)
      - name: Build Package (main only, optional)
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        run: |
          python -m pip install build
          python -m build

      - name: Upload Artifact (wheel) - main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: ai-wheel
          path: ai/dist/*.whl
          retention-days: 7

```

## 7. 기술 스택별 CI 실행 전략

codoc 프로젝트는 단일 언어가 아닌 **다중 기술 스택(SPA + JVM + Python)** 구조를 가진다.  
따라서 기술 스택별 특성과 빌드 비용을 고려해 CI 전략을 분리 설계한다.

### 7.1 Backend (Spring Boot / **Java 21**)
- 런타임: **Java 21 (LTS)**
- 빌드 도구: Gradle Wrapper
- 기본 검증 단계:
  - `clean build` → `test` → `check`
- 정적 분석:
  - 코드 스타일/버그: `gradle check`(Checkstyle/SpotBugs 등 포함 가능)
  - (선택) 의존성 취약점: Dependency-Check 등
- 산출물:
  - `main` 브랜치에서만 JAR 업로드(릴리즈 이력/롤백 목적)

**설계 의도**
- PR 단계에서 컴파일/테스트/정적 분석으로 회귀를 차단
- `main`에서만 아티팩트 보관하여 저장 비용 및 관리 복잡도 최소화

---

### 7.2 Frontend (Node / React·Next.js)
- 런타임: Node **LTS**
- 의존성 관리: `npm ci`(재현성 보장)
- 기본 검증 단계:
  - Lint: `npm run lint`
  - Format: `npm run format:check`
  - 의존성 보안: `npm audit --audit-level=high`
  - Test: `npm test --if-present`
  - Build: `npm run build`
- 산출물:
  - `main`에서만 정적 빌드 결과 업로드

**설계 의도**
- Lint/Format/Dependency Audit을 분리해 **코드 스타일·보안·품질을 단계적으로 검증**
- 단순 `lint`에 그치지 않고 **의존성 취약점(High+)을 CI 실패 조건**으로 설정

---

### 7.3 AI Service (FastAPI / Python)
AI 서비스는 다음 특성으로 인해 **경량 검증 중심**으로 CI를 설계한다.
- PyTorch/TensorFlow 등 대형 프레임워크 사용 가능성
- 모델 가중치 및 외부 리소스로 인한 빌드 시간/용량 부담

**기본 검증 단계**
- Lint: `ruff` 또는 `flake8`
- 테스트: `pytest`
- 의존성 보안: `pip-audit`(High 이상 실패)
- (선택) 패키징: `python -m build` (오직 `main`에서만)

#### 7.3.1 Python 기반 CI 구성 시 유의사항
- **모델 가중치/대형 바이너리는 CI에서 제외**  
  → Git LFS 또는 S3 등 외부 스토리지로 관리
- **모델/이미지 빌드는 별도 파이프라인으로 분리**  
  → CI는 런타임 검증(import/단위 테스트/보안) 중심
- 대형 프레임워크(Pytorch/TensorFlow) 사용 시:
  - 캐시 적극 활용
  - `main`에서만 패키징 수행
  - 장기적으로는 릴리즈 전용 파이프라인 분리 고려

---

## 8. 정적 분석(Static Analysis) 및 품질 정책

### 8.1 정적 분석 구성(확장)
초기 단계에서도 **코드 품질·보안·의존성**을 함께 검증한다.

- **Frontend**
  - Lint: ESLint
  - Format: Prettier(`format:check`)
  - Dependency: `npm audit --audit-level=high`
- **Backend**
  - 코드/버그: `gradle check`(Checkstyle/SpotBugs 등)
  - (선택) 의존성 취약점 검사 도구
- **AI(Python)**
  - 코드: ruff/flake8
  - Dependency: `pip-audit`

> 단순 `lint`에 그치지 않고 **포맷/보안/의존성**까지 포함하는 것이 목표다.

### 8.2 SonarCloud 연계(단계적 도입)
- CI 안정화 이후 도입
- Quality Gate(coverage/bug/vulnerability) 기준을 명시
- 초기에는 과도한 병목 방지를 위해 실패 기준을 보수적으로 설정

### 8.3 오탐(False Positive) 대응 정책
정적 분석 도구는 업데이트 권고/경미 이슈로 CI가 과도하게 실패할 수 있다.

- **실패 기준**: Critical/High만 CI 실패
- Medium/Low는 기술부채로 백로그 관리
- 오탐 발생 시:
  - 규칙 예외(Allowlist) 또는 임계값 조정
  - 이슈/PR에 근거 기록 후 조치

---

## 9. 빌드 성능 최적화 전략

### 9.1 병렬 실행 구조
- 워크플로우를 서비스 단위(`backend/frontend/ai`)로 분리
- PR에서 **변경된 서비스만 실행(paths)** 하여 불필요한 실행 제거

### 9.2 의존성 캐싱 전략
- Gradle: `actions/setup-java` 캐시
- npm: `actions/setup-node` 캐시
- pip: `actions/setup-python` 캐시

### 9.3 최적화 항목 정리(표)

| 최적화 항목 | 적용 위치 | 기대 효과 |
|---|---|---|
| paths 필터 | 워크플로우 트리거 | 변경된 서비스만 실행 |
| 의존성 캐시 | setup 단계 | 설치 시간 대폭 단축 |
| 병렬 실행 | 워크플로우 분리 | 전체 대기 시간 감소 |
| 테스트 차등 | 브랜치 정책 | 속도/품질 균형 |
| 무거운 AI 분리 | AI 파이프라인 | 러너 제한/시간 초과 방지 |

---

## 10. 아티팩트 및 결과물 관리 전략

### 10.1 저장 원칙
- **`main` 브랜치에서만 아티팩트 보관**
- PR/개발 단계에서는 저장하지 않아 비용·관리 복잡도 최소화

### 10.2 보관 정책 및 스토리지 최적화
- 대용량 산출물은 **7~14일** 단기 보관
- 불필요한 누적 방지

### 10.3 재빌드 및 이력 관리
- `main` push마다 릴리즈 후보 산출물 보관
- 장애 시 직전 아티팩트로 롤백 가능

---

## 11. CI 결과 활용 및 운영 자동화

### 11.1 CI 상태 시각화
- `main` 기준 CI Badge를 README/Wiki에 노출

### 11.2 실패 알림 및 대응
- PR 작성자가 1차 수정
- Required Checks 실패 시 **병합 금지(우회 금지)**

CI 실패 시 다음과 같은 방식으로 결과를 활용한다.

- Pull Request 병합 차단
    - GitHub Required Status Check 설정을 통해 CI 실패 시 dev / main 브랜치 병합 불가
- 즉각적인 피드백 제공
    - GitHub Actions 결과를 PR 화면에서 바로 확인 가능
- 기본 알림 활용
    - GitHub 이메일 및 앱 알림을 통해 실패 상황 공유
    - Discord 연동으로 팀 실시간 알림 가능

### 11.3 PR 코멘트 자동화
- 초기에는 기본 로그 확인
- 필요 시 실패 원인 요약 코멘트 자동화 도입

---

## 12. GitHub Actions 운영 이슈 및 대응 전략

### 12.1 퍼블릭/프라이빗 저장소
- 현재는 **퍼블릭 저장소 기준**
- 프라이빗 전환 대비:
  - 캐시 적극 활용
  - 워크플로우 분리/경량화
  - AI 빌드 분리 전략 유지

### 12.2 장시간 실행 우회
- 캐시, 분리, AI 경량화
- 필요 시 러너 전략 검토(운영 비용/보안 고려)

---

## 13. GitHub 설정 및 운영 가이드

### 13.1 Branch Protection Rules
- `develop`, `main` 보호 적용

### 13.2 필수 CI Job(Required Checks)
- `backend-ci`
- `frontend-ci`
- `ai-ci`

### 13.3 운영 시 유의사항
- CI 실패 상태에서 병합 금지
- 임시 스킵 시 반드시 근거 기록

---

## 14. CI 파이프라인 전체 흐름도

1) `feature/*`에서 작업 → PR(`develop`)  
2) CI 자동 실행(경로 기반)  
3) 실패 시 병합 차단(Required Checks)  
4) 성공 시 `develop` 병합  
5) `develop → main` PR 검증  
6) `main` 병합/푸시 → 아티팩트 생성  
7) (향후) CD 파이프라인 연계