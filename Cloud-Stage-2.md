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
> **재현 가능한 검증 체계**가 부재하여 변경이 누적될수록 운영 리스크가 증가한다.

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

- 검증 통과 후 병합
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
  - **GitHub Actions**: **public 사용시 추가 비용 없음**
  - **CircleCI**: 무료 6,000분 내 → **이후 크레딧 기반 과금**
  - **GitLab CI**: 무료 400분 초과 가능 → **유료 전환 가능성 높음**
  - **Jenkins**: CI 분 자체는 무료이나 **EC2/VM 비용 + 운영·보안 관리 인력 비용**이 상시 발생

---

### 3.3 최종 도구: GitHub Actions

GitHub Actions는 본 프로젝트의 평가 기준을 가장 균형 있게 충족하는 도구로 판단하였다.

- **비용 효율성**  
  - Public 저장소: CI 실행 시간 무제한 무료  
  - Private 저장소: 월 2,000분 무료 제공으로 초기 단계 비용 0원 가능  
  → MVP 단계에서 비용 부담 없이 실험/운영 가능

- **협업/학습 비용 최소화**  
  - GitHub 기반 협업 구조와 즉시 통합  
  - YAML 기반 선언적 설정으로 문서화/유지보수 용이  
  - PR 중심 개발 흐름과 자연스럽게 연계되어 코드 리뷰·검증 프로세스 일관성 확보

- **인프라 요구사항 최소화**  
  - 별도 CI 서버 구축/운영 불필요  
  - 보안, 백업, 러너 관리 등 인프라 운영 부담 제거

> 따라서 codoc 프로젝트의 초기 단계(비용 최소화, 빠른 도입, 낮은 운영 부담)와 <br>
> 향후 CD(지속적 배포) 확장 가능성을 모두 고려할 때, <br>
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
> (빌드/테스트는 Runner에서, 서비스는 운영 서버에서)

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

#### 6.3.1 backend-ci.yml (Spring Boot / Java 21)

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
  workflow_dispatch: {}

permissions:
  contents: read

concurrency:
  group: backend-ci-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  build-test:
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

      - name: Grant execute permission for gradlew
        run: chmod +x ./gradlew

      # (빌드 + 테스트 + 정적 분석)
      - name: Build & Test & Check
        run: ./gradlew clean build --no-daemon

      # 의존성 취약점 검사 (실패해도 CI는 통과)
      - name: Dependency Vulnerability Scan (optional)
        run: ./gradlew dependencyCheckAnalyze || true

      # main 브랜치에 push된 경우만 아티팩트 업로드
      - name: Upload Artifact (JAR) - main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar-${{ github.sha }}
          path: backend/build/libs/*.jar
          if-no-files-found: error
          retention-days: 14
```

#### 6.3.2 frontend-ci.yml (Node / 정적 분석 확장)
```yaml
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
  workflow_dispatch: {}

permissions:
  contents: read

concurrency:
  group: frontend-ci-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  verify:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js (20)
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json

      - name: Install
        run: npm ci

      - name: Lint (if present)
        run: npm run lint --if-present

      - name: Format Check (if present)
        run: npm run format:check --if-present

      - name: Typecheck (if present)
        run: npm run typecheck --if-present

      - name: Dependency Audit (warn-only)
        run: npm audit --audit-level=high || true

      - name: Test (if present)
        run: npm test --if-present

      - name: Build
        run: npm run build

      - name: Detect build output
        id: out
        run: |
          OUT=""
          [ -d dist ] && OUT="$OUT dist"
          [ -d build ] && OUT="$OUT build"
          [ -d .next ] && OUT="$OUT .next"
          OUT="$(echo $OUT | xargs)"
          echo "paths=$OUT" >> $GITHUB_OUTPUT
          echo "Detected: $OUT"

      - name: Upload Artifact - main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build-${{ github.sha }}
          path: |
            frontend/${{ steps.out.outputs.paths }}
          if-no-files-found: error
          retention-days: 14
```

> 고민 내용

## 의존성 취약점 검사(npm audit) 처리 방식
### 선택지 비교

| 옵션 | 설정 예시 | PR 차단 여부 | 장점 | 단점 | 추천 상황 |
|---|---|---:|---|---|---|
| Warn-only | `npm audit --audit-level=high \|\| true` | ❌ | 개발 흐름 유지, 취약점은 로그로 인지 | 취약점이 있어도 머지 가능 | 초기/소규모 팀, 의존성 변경이 잦은 FE |
| Always fail | `npm audit --audit-level=high` | ✅ | 취약점 기준을 강하게 강제 | transitive 취약점으로 PR이 자주 막힘 | 규제/보안 기준 엄격, 운영 정책 강함 |
| Main only fail | main push에서만 fail | 조건부 | PR 흐름 유지 + 운영 반영 전 차단 | 구성 복잡도 증가 | CI/CD 성숙 단계 |

### 이번 결정
- PR 단계 생산성을 우선하여 **Warn-only** 채택  
  - `npm audit --audit-level=high || true`

-> 취약점은 항상 보이되, PR을 과도하게 막지 않도록 설계했다.  
(향후 운영/배포 파이프라인이 정착되면 main/CD 단계에서 fail로 강화 가능)

#### 6.3.3 ai-ci.yml (FastAPI / Python, 무거운 모델 분리)

```yaml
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
  workflow_dispatch: {}

permissions:
  contents: read

concurrency:
  group: ai-ci-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  verify:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ai

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: |
            ai/requirements.txt
            ai/requirements-dev.txt

      - name: Install deps
        run: |
          python -m pip install --upgrade pip
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
          if [ -f requirements-dev.txt ]; then pip install -r requirements-dev.txt; fi
          pip install ruff build

      - name: Lint (ruff)
        run: ruff check .

      - name: Tests (pytest, if present)
        run: |
          if python -c "import importlib.util; import sys; sys.exit(0 if importlib.util.find_spec('pytest') else 1)"; then
            pytest -q
          else
            echo "pytest not installed. Skipping tests."
          fi

      # 초기엔 깨짐 방지 위해 warn-only로 했음
      - name: Dependency Audit (pip-audit, warn-only)
        run: |
          pip install pip-audit
          pip-audit -l || true

      - name: Build (wheel/sdist) - main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        run: |
          python -m build
          ls -al dist

      - name: Upload Artifact (dist) - main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: ai-dist-${{ github.sha }}
          path: ai/dist/*
          if-no-files-found: error
          retention-days: 14
```

## 7. 기술 스택별 CI 실행 전략

codoc 프로젝트는 **Frontend(SPA) + Backend(JVM) + AI(Python)** 로 구성된 다중 스택 구조를 가진다. <br>
따라서 기술 스택별 특성과 빌드 비용을 고려해 CI 전략을 분리 설계한다.

> 공통 원칙  
> - PR 단계: **빠른 실패(Fail Fast)** + **병합 차단(Required Checks)**
> -> lint, test, build 실패하면 바로 실패 표시하고 merge 버튼 비활성화 -> 문제 있는 코드는 아예 합쳐지지 못하게 막는다.  
> - main 단계: **릴리즈 기준 산출물(artifact)을 생성/보관**  
> - 모델/대형 바이너리/가중치는 CI에서 제외하고(원칙), 별도 파이프라인로 분리(향후)

### 7.1 Backend

#### 7.1.1 목표
- PR 단계에서 **컴파일/테스트/정적 분석**을 강제하여 회귀를 차단한다.
- main에서만 JAR를 보관하여 **롤백/이력 관리**를 가능하게 한다.

#### 7.1.2 기본 실행 단계
| 단계 | 명령/도구(예시) | 목적 | PR 적용 | main 적용 |
|---|---|---|---:|---:|
| Build | `./gradlew clean build` | 빌드 가능 여부 검증 | ✅ | ✅ |
| Unit Test | `./gradlew test` | 회귀 차단 | ✅ | ✅ |
| Static(코드 품질) | `./gradlew check` | 스타일/잠재 버그 탐지 | ✅ | ✅ |
| Dependency Audit(선택) | OWASP Dependency-Check 등 | 의존성 취약점 탐지 | ✅(정책화) | ✅ |

> ./gradlew clean build -> 이전 빌드 결과 다 삭제하고 처음부터 다시 컴파일 + 패키징 해서 숨겨진 파일/캐시 때문에 성공하는 경우를 방지 <br> 
> ./gradlew test -> 모든 단위 테스트 실행(회귀 차단)<br>
> ./gradlew check -> 지금은 에러가 아니지만 나중에 버그 날 수 있는 코드를 탐지 <br>
> Dependency-Check -> 코드 말고 의존성 자체가 위험한지 확인 <br>

#### 7.1.3 정적 분석/보안 점검 설계(초기 → 확장)
- **초기(필수)**: `check`(예: Checkstyle/SpotBugs가 포함되도록 Gradle에 구성)
- **확장(선택)**:  
  - OWASP Dependency-Check(취약점 스캔)  
  - SonarCloud(품질 게이트/커버리지)

> 실패 기준(초기 권장)  
> - “코드 규칙 위반”은 실패로 처리  
> - “취약점 스캔”은 초기에는 **High/Critical 위주로 차단**, Medium/Low는 백로그로 관리

#### 7.1.4 산출물(artifact) 정책
| 항목 | 정책 |
|---|---|
| 업로드 브랜치 | `main`에서만 업로드 |
| 대상 파일 | `build/libs/*.jar` |
| 보관 기간 | 14일(초기 권장) |
| 이유 | PR마다 쌓이는 비용/관리 복잡도 방지 + 롤백을 위한 최소 보관 |

---

### 7.2 Frontend
#### 7.2.1 목표
- PR 단계에서 **lint/format/의존성 보안/audit + 빌드 검증**을 통해 품질 기준을 고정한다.
- main에서만 빌드 산출물을 보관하여 배포 기준점을 만든다.

#### 7.2.2 기본 실행 단계
| 단계 | 명령/도구(예시) | 목적 | PR 적용 | main 적용 |
|---|---|---|---:|---:|
| Install(재현성) | `npm ci` | 동일 환경 재현 | ✅ | ✅ |
| Lint | `npm run lint` | 코드 오류/스타일 | ✅ | ✅ |
| Format Check | `npm run format:check` | 포맷 통일 강제 | ✅ | ✅ |
| Dependency Audit | `npm audit --audit-level=high` | 의존성 취약점 차단 | ✅ | ✅ |
| Test(선택) | `npm test --if-present` | 회귀 차단 | ✅ | ✅ |
| Build | `npm run build` | 배포 가능성 검증 | ✅ | ✅ |


#### 7.2.3 “정적 분석 확장” 범위 정의
Frontend에서 “정적 분석”은 lint만이 아니라 아래를 포함한다.

| 범주 | 예시 | CI에서의 의미 |
|---|---|---|
| 스타일/규칙 | ESLint | 리뷰 전 자동 차단 |
| 포맷 | Prettier | 코드 일관성 강제 |
| 의존성/보안 | npm audit | 취약점(High+) 유입 차단 |
| 타입(선택) | TypeScript typecheck | 런타임 오류 예방 |

> 실패 기준 권장  
> - Format/Lint 실패: PR 병합 차단  
> - Audit: High 이상 실패(초기 기준)  
> - 타입체크는 초기에는 `continue-on-error`로 시작 후 강화 가능

#### 7.2.4 산출물(artifact) 정책
| 항목 | 정책 |
|---|---|
| 업로드 브랜치 | `main`에서만 업로드 |
| 대상 | React build 결과(예: `build/`) 또는 Next 결과(예: `.next/` 또는 `out/`) |
| 보관 기간 | 7일(초기 권장) |
| 이유 | 정적 파일은 재생성 가능하므로 짧게 보관 + 저장량 통제 |

## 아티팩트 업로드 정책
- `main` 브랜치에 push된 경우에만 업로드
- 빌드 출력은 프로젝트에 따라 `dist`, `build`, `.next` 중 존재하는 디렉터리를 자동 감지하여 업로드
> PR마다 산출물이 쌓여 혼선이 생기는 것을 방지하고, 배포 후보만 보관

---

### 7.3 AI Service (FastAPI / Python)
#### 7.3.1 목표
- PR 단계에서 **경량 검증 중심(lint/test/audit)** 으로 빠르게 신뢰성을 확보한다.
- “모델/가중치/대형 프레임워크”로 인한 CI 폭발(시간/용량)을 방지한다.

#### 7.3.2 기본 실행 단계(권장)
| 단계 | 명령/도구(예시) | 목적 | PR 적용 | main 적용 |
|---|---|---|---:|---:|
| Install | `pip install -r requirements.txt` | 실행 환경 구성 | ✅ | ✅ |
| Lint | `ruff check .`(또는 flake8) | 코드 오류/규칙 | ✅ | ✅ |
| Format Check(권장) | `ruff format --check .` | 포맷 통일 | ✅ | ✅ |
| Dependency Audit | `pip-audit` | 취약점 탐지 | ✅ | ✅ |
| Test | `pytest -q` | 회귀 차단 | ✅ | ✅ |
| Package Build(선택) | `python -m build` | 배포 패키징 | ❌ | ✅(선택) |

#### 7.3.3 Python 기반 CI 구성 시 유의사항(중요)

**(1) 모델/가중치/대형 바이너리 CI 제외(원칙)**  
- `.pt`, `.bin`, `.safetensors`, 대형 checkpoint 등은 **레포/CI에 직접 포함하지 않는다.**
- 필요 시:
  - Git LFS 또는 외부 스토리지(S3 등)로 분리
  - 런타임에서 다운로드(권한/캐시/버전 관리 포함)

**(2) PyTorch/TensorFlow 사용 시 “러너 부담” 관리**
| 이슈 | 영향 | 대응(초기 권장) |
|---|---|---|
| 설치 시간이 길어짐 | CI 전체 지연 | 캐시 적극 활용, 의존성 최소화 |
| 빌드/테스트가 무거워짐 | 시간 초과 위험 | PR에서는 단위 테스트만, 통합 테스트는 별도 |
| 용량 증가 | 저장/전송 비용 증가 | 아티팩트 최소화, main에서만 패키징 |

**(3) 실행 검증(Import/Startup) 최소 체크**
- PR 단계에서는 “서버 기동”까지 하지 않더라도  
  `import` 레벨에서 오류가 나면 치명적이므로 **간단한 import 검증**을 추가하는 것을 권장한다.
  - 예: `python -c "from app.main import app"`

#### 7.3.4 산출물(artifact) 정책
| 항목 | 정책 |
|---|---|
| 업로드 브랜치 | `main`에서만 업로드 |
| 대상 | `dist/*.whl` 또는 최소 패키징 결과 |
| 보관 기간 | 7일(초기 권장) |
| 이유 | 모델/가중치 제외를 전제로 패키징 결과만 최소 보관 |

---

## 8. 정적 분석(Static Analysis) 및 품질 정책

> Lint = 코드 스타일 검사(변수 미사용, 잘못된 문법, 규칙 위반 잡아줌)<br>
> Format = 코드 정렬 규칙 검사(들여쓰기, 줄바꿈, 따옴표 규칙 등)<br>
> Dependency Audit = 보안 취약 라이브러리 검사(High 이상 취약점 발견 시 CI 실패)

### 8.1 정적 분석 구성(포맷/의존성/보안 확장)

초기 단계에서도 “lint만”이 아니라 **포맷 + 의존성 보안 + (선택) 코드 보안**까지 포함해 품질 기준을 팀 규칙으로 고정한다.

| 스택 | 범주 | 도구/명령(예시) | 실패 기준(초기 권장) |
|---|---|---|---|
| Frontend | Lint | `npm run lint` | 실패 |
| Frontend | Format | `npm run format:check` | 실패 |
| Frontend | Dependency | `npm audit --audit-level=high` | High 이상 실패 |
| Backend | Static | `./gradlew check` | 실패 |
| Backend | Dependency(선택) | `dependencyCheckAnalyze` 등 | High/Critical 위주 차단(권장) |
| AI(Python) | Lint | `ruff check .` | 실패 |
| AI(Python) | Format | `ruff format --check .` | 실패 |
| AI(Python) | Dependency | `pip-audit` | High 위주 차단(권장) |

> 핵심: “포맷/의존성/보안”을 포함한 정적 분석을 CI에 넣어 **PR 병합 이전에 강제**한다.

### 8.2 SonarCloud 연계(단계적 도입)
- CI 안정화 이후 도입
- 초기에는 과도한 실패를 막기 위해:
  - Quality Gate를 완화하거나
  - “가시화(리포트)” 중심으로 시작 후 단계적으로 강화한다.

### 8.3 오탐(False Positive) 대응 정책
정적 분석/보안 스캔은 오탐이 발생할 수 있으므로 다음 정책으로 운영한다.

| 항목 | 정책 | 설명 |
|---|---|---|
| 실패 기준 | 초기에는 **Critical/High 중심** | 진짜 위험한 것만 막음 |
| Medium/Low | 기술 부채로 백로그 관리 | CI는 통과, 백로그에 기록 |
| 예외 처리 | Allowlist/Rule 제외는 근거(이슈/PR) 남긴 후 적용 | 예외로 허용되는것을 설정 |
| 업데이트로 인한 실패 | 버전 업데이트/규칙 조정으로 재현 가능하게 해결 | 라이브러리 버전 조정으로 해결 |

---

## 9. 빌드 성능 최적화 전략

codoc는 멀티 스택(Frontend/Backend/AI) 구조이므로, “모든 걸 매번 풀로 돌리는 CI”는 실행 시간이 빠르게 늘어난다.  
따라서 **트리거/캐시/병렬화/검증 범위 차등화**로 비용과 시간을 통제한다.

### 9.1 병렬 실행 구조(서비스 단위 분리)

- 워크플로우를 서비스 단위로 분리한다.
  - `.github/workflows/frontend-ci.yml`
  - `.github/workflows/backend-ci.yml`
  - `.github/workflows/ai-ci.yml`
- PR에서는 변경된 영역만 실행하도록 `paths` 필터를 적용한다.
- 결과적으로 “전체 레포 CI 1개”보다 **실행 시간/대기 시간**이 줄어든다.

### 9.2 의존성 캐싱 전략
의존성 설치가 CI 시간의 대부분을 차지하므로, 캐싱을 기본으로 적용한다.

| 스택 | 캐시 대상 | 적용 방식(예시) | 기대 효과 |
|---|---|---|---|
| Backend(Gradle) | `~/.gradle` | `actions/setup-java` 또는 `gradle/actions/setup-gradle` 캐시 | 빌드 시간 단축 |
| Frontend(npm) | `~/.npm` | `actions/setup-node` 캐시 + `npm ci` | 설치 시간 단축 |
| AI(pip) | `~/.cache/pip` | `actions/setup-python` 캐시 | 설치 시간 단축 |


### 9.3 실행 시간 개선(우선순위 기반)

CI 최적화는 “성능 테크닉”이 아니라, **불필요한 실행을 줄이는 것**이 먼저다.

#### (1) 변경 감지 기반 실행(paths)
- 가장 큰 효과
- 멀티 스택에서 특히 중요

#### (2) PR 단계 검증 범위 조절
- PR: 빠른 피드백(필수 검증 위주)
- main: 릴리즈 기준(필요하면 더 강하게)

#### (3) AI 무거운 작업 분리
- 모델/가중치, 이미지 빌드, GPU 필요한 작업은 CI에서 제외(원칙)
- 필요 시 릴리즈 전용 워크플로우로 분리

---

### 9.4 최적화 항목 정리(표)

| 최적화 항목 | 적용 위치 | 적용 방법 | 기대 효과 | 우선순위 |
|---|---|---|---|---|
| paths 필터 | 트리거 | 변경된 서비스만 실행 | 불필요 실행 제거 | ★★★★★ |
| 의존성 캐시 | setup | Gradle/npm/pip 캐시 | 설치 시간 단축 | ★★★★★ |
| 워크플로우 분리 | 구조 | FE/BE/AI 분리 | 병렬/독립 실행 | ★★★★☆ |
| PR/MAIN 차등 | 정책 | PR은 경량, main은 강화 | 속도/품질 균형 | ★★★★☆ |
| 보안 스캔 기준 조절 | 정책 | High/Critical만 차단 | 오탐/노이즈 감소 | ★★★☆☆ |
| 테스트 범위 점진 확장 | 운영 | 핵심 도메인부터 확대 | 비용/효과 균형 | ★★★☆☆ |

---
## 10. 아티팩트 및 결과물 관리 전략

GitHub Actions의 artifact 업로드/보관은 “편리함”과 동시에 **스토리지/관리 비용**으로 연결된다.  
따라서 codoc는 초기 단계에서 **main 중심 최소 보관** 원칙을 사용한다.

### 10.1 아티팩트 저장 원칙

- `main` 브랜치에서만 업로드(릴리즈/롤백 목적)
- PR/feature 단계에서는 업로드하지 않음(원칙)
- 예외: 디버깅이 필요한 경우에만 **실패 시** 리포트 업로드

---

### 10.2 보관 정책 및 스토리지 최적화

#### (1) 보관 기간(retention-days) 정책
| 대상 | 저장 브랜치 | 보관 기간(권장) | 이유 |
|---|---|---:|---|
| Backend JAR | main | 14일 | 롤백/배포 기준점 |
| Frontend 빌드 산출물 | main | 7일 | 재생성 쉬움 |
| AI wheel | main | 7일 | 재생성 쉬움(모델 제외 전제) |
| 테스트/리포트 | 실패 시에만 | 3일 | 디버깅 후 불필요 |

#### (2) “큰 파일” 관리 원칙
- 모델 가중치/대형 바이너리/학습 산출물은 artifact로 저장하지 않는다.
- 필요 시 외부 스토리지로 관리하고 버전 정책을 별도로 둔다.

---

### 10.3 재빌드 및 이력 관리 전략

- `main` 기준으로 “배포 가능한 상태”의 아티팩트를 남겨 롤백을 단순화한다.
- 태그 전략은 CD 도입 시점에 맞춰 확장한다(초기에는 main 아티팩트 보관으로 대체 가능).

> 운영 가이드(간단)
> - “배포 기준”이 필요하면 main push 시점의 artifact를 사용  
> - 보관 기간이 지난 경우는 동일 커밋/태그로 재빌드
---

## 11. CI 결과 활용 및 운영 자동화

### 11.1 CI 상태 시각화
- `main` 기준 CI Badge를 README/Wiki에 노출

### 11.2 실패 알림 및 대응
#### 대응 원칙
- PR 작성자가 1차 책임(가장 빠르게 수정 가능)
- Required Checks 실패 시 **병합 금지**

#### 알림 채널(선택)
- GitHub 기본 알림(이메일/앱)
- 팀 채널(Discord/Slack) 연동은 운영 성숙도에 맞춰 도입

### 11.3 PR 코멘트 자동화
- 초기에는 기본 로그 확인
- 필요 시 실패 원인 요약 코멘트 자동화 도입

---

## 12. GitHub Actions 운영 이슈 및 대응 전략

### 12.1 퍼블릭/프라이빗 저장소 고려사항

- 현재 운영은 **퍼블릭 저장소 기준**으로 설계한다.
- 단, 프라이빗 전환 가능성을 고려해 **시간/비용 최적화는 동일하게 적용**한다.

| 이슈 | 영향 | 대응(권장) |
|---|---|---|
| 프라이빗 시 실행 시간 제한/비용 | 사용량 기반 비용 증가 가능 | paths/캐시/워크플로우 분리로 통제 |
| AI 의존성 무거움 | 타임아웃/지연 | AI 파이프라인 경량화, 패키징은 main만 |
| 의존성 설치 지연 | 전체 CI 증가 | 캐시, lockfile 기반 설치, 병렬화 |

---

### 12.2 장시간 실행 우회 전략
- **캐시**: 설치/빌드 시간을 가장 크게 줄임
- **워크플로우 분리**: 불필요한 실행 제거
- **AI 무거운 작업 분리**: 모델/이미지/가중치 제외
- 필요 시(추후):
  - self-hosted runner 검토

---

## 13. GitHub 설정 및 운영 가이드

### 13.1 Branch Protection Rules
- `develop`, `main`에 보호 규칙을 적용한다.
- 직접 push를 제한하고 PR 기반 병합을 강제한다.

### 13.2 필수 CI Job(Required Checks)
- `backend-ci`
- `frontend-ci`
- `ai-ci`

### 13.3 운영 시 유의사항

- CI 실패 상태에서 병합 금지(우회 금지)
- 보안 스캔/정적 분석의 임계값 변경은 반드시 근거(이슈/PR) 기록
- lockfile/버전 정책(노드/자바/파이썬)은 문서에 명시하고 통일

---

## 14. CI 파이프라인 전체 흐름도
1) `feature/*` 브랜치에서 개발  
2) `develop` 대상 PR 생성  
3) CI 자동 실행(paths 기반으로 필요한 워크플로우만)  
4) 실패 시 병합 차단(Required Checks)  
5) 성공 시 `develop` 병합  
6) `develop → main` PR 생성 및 최종 검증  
7) `main` 병합/푸시 시 릴리즈 기준 검증 + 아티팩트 업로드  
8) (향후) CD 파이프라인 연계(배포 자동화)로 확장

## 15. CI 파이프라인 전체 흐름도
```mermaid
flowchart TB
    %% Trigger
    TRIGGER["[ Trigger ]<br/>Pull Request / Push<br/>- feature/* → develop<br/>- hotfix/* → main<br/>- develop → main<br/><br/>✔ paths 기반 트리거 → 변경된 서비스 워크플로우만 실행<br/>✔ Required Checks 실패 시 병합 불가"]

    %% PR Stage
    PR_STAGE["PR 단계"]

    subgraph PR_VERIFY["PR 검증 (서비스별 병렬 실행)"]
        BE_PR["Backend (Java21)<br/>- Build<br/>- Unit Test<br/>- Static Check"]
        FE_PR["Frontend (Node)<br/>- npm ci<br/>- Lint<br/>- Format Check<br/>- Audit (High+)<br/>- Test (Optional)<br/>- Build"]
        AI_PR["AI (Python)<br/>- pip install<br/>- ruff check<br/>- ruff format<br/>- Dependency Audit<br/>- Test<br/>- Import Check"]
    end

    FAIL_PR["❌ CI 실패(PR)<br/>→ 병합 차단"]
    PASS_PR["✅ CI 성공(PR)<br/>→ 병합 가능"]

    %% Develop Stage
    DEV_MERGE["PR Merge → develop<br/><br/>※ 기본 정책: PR 단계 검증을 신뢰<br/>※ 필요 시에만 develop push 트리거 활성화"]
    DEV_STAGE["[ develop 단계 : 통합 안정화 ]<br/>- 통합 테스트<br/>- 보안 스캔 확장<br/>- 성능/리그레션 검증"]
    DEV_OK["develop 기준 기능 통합 안정화 완료<br/>→ Release 후보 상태"]

    %% Main Stage
    MAIN_MERGE["PR Merge / Push → main<br/>(릴리즈 기준 브랜치)"]
    MAIN_STAGE["[ main 단계 : 릴리즈 파이프라인 ]<br/>목적: 배포 가능 상태 보증"]

    subgraph MAIN_VERIFY["릴리즈 검증 (main)"]
        BE_MAIN["Backend<br/>- Build/Test<br/>- Static Check<br/>- Artifact (JAR)<br/>(14일 보관)"]
        FE_MAIN["Frontend<br/>- Lint/Format<br/>- Audit/Test<br/>- Build<br/>- Artifact<br/>(7일 보관)"]
        AI_MAIN["AI<br/>- Lint/Format<br/>- Audit/Test<br/>- Package (선택)<br/>- Artifact<br/>(7일 보관)"]
    end

    FAIL_MAIN["❌ CI 실패(main)<br/>→ 릴리즈 중단"]
    PASS_MAIN["✅ CI 성공(main)<br/>→ 배포 준비 완료"]

    AI_NOTE["※ AI 모델/가중치/GPU 작업은 CI에서 제외<br/>→ 외부 스토리지 / 별도 파이프라인으로 분리"]

    FINAL["배포 준비 완료<br/>- main 기준 artifact 확보<br/>- 장애 시: 직전 artifact로 즉시 롤백 가능"]

    %% Notifications (Optional)
    NOTI_NOTE["[ 알림 채널 ]<br/>- GitHub 기본 알림(메일/앱)<br/>- Discord 연동"]
    NOTI_FAIL["🔔 실패 알림<br/>PR 작성자/팀 채널로 통지"]
    NOTI_OK["🔔 성공 알림<br/>릴리즈/검증 성공 통지"]

    %% Flow
    TRIGGER --> PR_STAGE
    PR_STAGE --> PR_VERIFY

    PR_VERIFY --> FAIL_PR
    PR_VERIFY --> PASS_PR

    PASS_PR --> DEV_MERGE
    DEV_MERGE --> DEV_STAGE
    DEV_STAGE --> DEV_OK

    DEV_OK --> MAIN_MERGE
    MAIN_MERGE --> MAIN_STAGE
    MAIN_STAGE --> MAIN_VERIFY

    MAIN_VERIFY --> FAIL_MAIN
    MAIN_VERIFY --> PASS_MAIN

    PASS_MAIN --> AI_NOTE
    AI_NOTE --> FINAL

    %% Optional notification wiring
    FAIL_PR --> NOTI_NOTE --> NOTI_FAIL
    FAIL_MAIN --> NOTI_NOTE
    FINAL --> NOTI_NOTE --> NOTI_OK
```