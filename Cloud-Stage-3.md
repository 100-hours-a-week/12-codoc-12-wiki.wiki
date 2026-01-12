## 3단계: CD(지속적 배포) 파이프라인 구축 설계

---

## 1. CD 도입 개요

### 1.1 CD 도입 배경

코독 서비스는 모바일 기반 코딩테스트 학습 플랫폼으로, 사용자가 문제 풀이 및 챗봇과 상호작용하는 도중 서비스 중단이 발생하면 학습 몰입도가 크게 저하된다.

MVP 이후 기능 개선과 UI 수정이 잦아지면서 활동 시간대에도 배포가 발생할 가능성이 높아, 기존 Big-Bang 배포 방식은 사용자 경험 측면에서 적절하지 않다고 판단하였다.

이에 따라 단일 VM 환경에서도 적용 가능한 Nginx 기반 프로세스 Blue-Green 배포 전략을 도입하여, 무중단 배포가 가능한 자동 CD 파이프라인을 구축하고자 한다.

- 첫째, 변경 사항을 빠르게 운영 환경에 반영함으로써 사용자 반응과 시스템 동작을 즉각적으로 검증하고, 피드백 루프를 단축하기 위함이다.
- 둘째, Blue-Green 배포 전략을 통해 신규 버전의 헬스체크 실패 시 트래픽 전환을 차단할 수 있어, 자동 배포로 인한 리스크를 구조적으로 흡수할 수 있기 때문이다.
- 셋째, 단일 운영 환경에서 개발, 배포, 운영을 동일 주체가 담당하는 구조상 수동 승인 단계의 실익이 낮으며, 불필요한 인적 개입을 최소화하는 것이 운영 효율 측면에서 더 합리적이라고 판단하였다.

다만 V2 단계로 확장될 경우, 서버 런타임에서 장시간 수행되는 기능의 증가 및 모듈 간 의존성으로 인해 자동 배포 리스크가 커질 수 있다. 이에 따라 해당 문제는 우선순위가 높은 개선 이슈로 관리하며, 이후 CD 전략 재검토의 기준으로 삼고자 한다.

---

### 1.2 기대 효과

- 사용자 활동 시간대 무중단 배포 실현
- 배포 실패 시 빠른 롤백 가능
- CI 산출물 기반 자동 배포로 수작업 제거
- Docker 도입 전 단계에서 운영 안정성 확보

---

## 2. CD 도구 선택 및 도입 필요성


### 2.1 CD 도구 선정 기준

현 시점에서 CD 도구 선정 시 다음 기준을 우선 고려하였다.

필수 요구사항
- Cloud 기반으로 별도 서버 운영이 필요 없을 것  
- GitHub와 연동 가능할 것  
- EC2 기반 애플리케이션 배포를 지원할 것  
- 무료 또는 소규모 서비스 기준 저비용으로 운영 가능할 것  

선택 요구사항  
- Blue-Green 또는 유사한 무중단 배포 전략 적용 가능
- AWS 환경과의 친화성
- 향후 컨테이너 기반 배포로 확장 가능성

단, 현재는 Docker 및 Kubernetes 기반 배포를 사용하지 않으므로
이를 전제로 한 도구는 우선순위에서 제외하였다.

### 2.2 후보 도구 비교

#### CD 도구 비교

도구 | 장점 | 단점 (현실적 리스크) | 비용 구조 (Private/설치형) | 예상 비용 (월)
-- | -- | -- | -- | --
GitHub Actions | GitHub 완전 통합, CI 연계 쉬움, 설정 단순, SaaS형 | 복잡한 승인 절차 구현 어려움, 배포 이력 가독성 저하, GitHub 장애 시 배포 불가 | 2,000분 무료, 초과 시 $0.008/분 | 0원 (초기 단계)
Jenkins | 자유도 매우 높음 | 운영 공수 과다, 서버 운영 필수 | 넓은 생태계와 레퍼런스, SW 무료, 인프라 비용 발생 | 4~6만원+ (t3.medium)
AWS CodeDeploy | AWS 환경 최적화, Blue-Green 및 자동 롤백 강력 지원 | 설정 러닝커브 존재, AWS 종속성 강함, 빌드 기능 부재 | 배포 1회당 $0.02 | 1~2천원 미만
CircleCI | 독보적인 빌드 속도(병렬 처리), UI/UX 직관성, 모바일 배포 강점 | 무료 플랜 소진 시 급격한 비용 상승, 설정 파편화 시 디버깅 어려움 | 6,000분 무료, 이후 플랜 기본료 발생 | 1.5만원+ (팀 기능 시)
Travis CI | 간단한 설정, 오픈소스 프로젝트와의 높은 친화성 | 상용 서비스 지원 부실, 유료화 이후 생태계 위축, 확장성 한계 | 유료 플랜 위주 | 9만원+ (최소 플랜)
Argo CD | GitOps 표준, K8s 상태 동기화 및 가시성 우수 | Kubernetes 필수, VM(EC2) 기반 배포 불가, 초기 구축 난이도 최상 | SW 무료, K8s 클러스터 비용 필수 | 10만원+ EKS)

#### 인스턴스 접근 도구 비교

구분 | SSM (Systems Manager) | IAM 기반 전송 (S3/CodeDeploy) | SSH Action (appleboy 등) | Self-hosted Runner
-- | -- | -- | -- | --
작동 원리 | EC2 에이전트가 AWS CLI를 통해 전달된 명령 수행 | S3에 빌드본 저장 후 CodeDeploy 에이전트가 호출 | GitHub 서버에서 내 EC2로 SSH 직접 원격 접속 | EC2 내부의 Runner가 GitHub 명령을 스스로 가져옴
보안성 | 높음 (인바운드 포트 폐쇄, IAM 제어) | 높음 (IAM 권한 기반, AWS 내부 통신) | 보통/낮음 (SSH 22번 포트 개방 필수) | 최고 (인바운드 완전 차단, 아웃바운드만 허용)
설정 난이도 | 보통 (IAM Role 및 에이전트 확인) | 보통/높음 (AppSpec.yml 설정 등 단계 많음) | 낮음 (IP 허용 및 Key 등록만 하면 끝) | 낮음 (설치 스크립트 복사 및 실행)
주요 특징 | 중앙 통제형 관리 (감사 로그 남음) | 배포 이력 관리 및 자동 롤백 강력 지원 | 가장 설정이 빠르지만 보안 구멍 발생 위험 | GitHub 환경과 동일한 권한/성능 활용 가능
비용 | 무료 (표준 관리 기능 이용 시) | 무료/유료 (배포당 비용 혹은 CodeBuild 연동) | 무료 (GitHub Actions 무료 시간 차감) | 무료 (인프라 비용은 별도, 시간 무제한)

---

### 2.3 최종 도구 선정

최종 선정 도구: GitHub Actions
선정 이유 및 근거
- 기존 CI 파이프라인과의 통합성: 이미 CI 파이프라인이 GitHub Actions 기반으로 구성되어 있어 CI 산출물(Artifact)과 자연스럽게 연계 및 CD 확장 가능.
- 운영 효율성 및 비용 절감: Cloud 기반 도구로 별도 인프라 구축 및 운영 부담이 없음. 프라이빗 저장소 기준 월 2,000분의 무료 제공량은 MVP 단계에서 충분한 양으로, 초기 비용 0원으로 운영 가능.
- 별도의 배포 전용 서버(Jenkins 등)나 복잡한 AWS 서비스(CodeDeploy) 설정 없이도 일관된 워크플로우 유지가 가능함.
- 확장 가능성: 현재 EC2 환경에 즉시 적용 가능하며, 향후 Docker 또는 ECS 기반 배포로 전환하더라도 동일한 CD 도구를 유지한 채 확장 가능성이 열려 있음.

현실적 리스크 관리
- 단점: GUI 기반의 전문적인 배포 기능 부재함.
- 대응책: 배포 성공/실패 여부를 discord 알림으로 자동화하고, Git Tag 기반의 롤백 워크플로우를 사전에 정의하여 관리적 한계를 기술적으로 극복함.


최종 선정 도구: SSH/SCP 및 단계적 고도화

[git actions 선택 사유]  
git actions, SCP/SSH + Linux User  
- 이유: 
 - 단일 배포 환경에서, 배포 대상과 지점이 명확해 파이프라인에 yaml파일을 작성할 수 있음.
 - 관리할 환경 변수또한 많지 않아, git actions을 CICD 파이프라인으로도 쉽게 사용할 수 있음.
 - 또한 2주 기간동안의 배포 횟수를 따졌을 때 private repositoy 기준으로도 무료 비용으로 이용할 수 있음.
 - 다른 CI/CD 기술과 같이 별도의 인프라나 환경을 설정할 필요 없이 빠르게 선택할 수 있음

이러한 이유로 빠르게 구축, 수정, 관리할 수 있어서 MVP환경에 가장 적합하다 판단하여 Git Action을 채택함.

---

## 3. 배포 전략 선택

### 3.1 배포 전략 후보 비교

| 전략 | 특징 | 장점 | 단점 | 채택 |
|------|------|------|------|------|
| Recreate(Big-Bang) | 기존 종료 후 신규 실행 | 구조 단순 | 서비스 중단 발생 | ❌ |
| Blue-Green | 신규 서버 준비 후 전환 | 무중단, 롤백 용이 | 포트 관리 필요 | ⭕ |
| Canary | 일부 트래픽 분산 | 안정성 높음 | LB 필요 | ❌ |
| Rolling | 순차 배포 | 클러스터 환경 적합 | 단일 인스턴스 불가 | ❌ |

### 3.2 CD 배포 전략 Blue-Green 선택 근거와 타 전략 미 선택 이유

이 서비스는 다음과 같은 환경적 제약을 가진다.

첫째, 단일 EC2 인스턴스 기반 환경이다.
Rolling 배포는 다중 인스턴스 또는 오케스트레이션 환경을 전제로 하므로 구조적으로 적용이 어렵다.

둘째, 별도의 L7 Load Balancer를 두지 않는다.
Canary 배포는 트래픽 비율 제어가 필수이기 때문에 Nginx 또는 ALB 레벨의 복잡한 라우팅 설정이 필요하며, 현재 단계의 서비스 규모와 운영 복잡도에 비해 과도하다.

셋째, 서비스 중단이 허용되지 않는 구조를 목표로 한다.
Recreate 방식은 배포 시점에 반드시 다운타임이 발생하므로 운영 서비스 배포 전략으로 부적합하다.

반면 Blue-Green 배포는 다음 요구사항을 충족한다.

신규 버전을 기존 서비스와 분리된 포트에서 기동한 뒤 헬스체크를 통해 정상 동작을 확인한 후, Nginx upstream 전환만으로 트래픽을 즉시 전환할 수 있다.
문제가 발생할 경우 기존 Blue 환경으로 즉시 롤백이 가능하여 장애 대응이 단순하다.

또한 Docker, ECS 등 컨테이너 기반 환경으로 전환하더라도 동일한 개념을 그대로 확장 적용할 수 있어, 향후 아키텍처 진화 측면에서도 적합하다.

#### Blue-Green 전략 선택으로 인한 한계점 극복 방안
t3.medium(RAM 4GB) 환경에서 상시 서비스(MySQL, Nginx 등) 구동 시 평시 메모리 점유율은 약 2GB(50%) 수준이나, Blue-Green 배포 시 신규 프로세스 추가 기동으로 인해 일시적인 메모리 고갈 위험이 존재함. 이를 해결하기 위해 다음과 같은 전략을 채택함.

##### 리소스 확보 전략 비교 및 선정
인스턴스 스펙 업: 상시 비용이 2배 증가하므로 비정기적 배포 이벤트 대응용으로는 부적합함.

선정 전략 (Blue-Green + Swap): 무중단 서비스와 장애 시 즉각 롤백(10분 유지)이라는 핵심 이점을 유지하면서 비용을 동결할 수 있는 '빌드 외부화 및 제한적 Swap' 방식을 최종 채택함.

1) 빌드와 실행의 완전 분리 (Build Offloading)
메모리 소모가 극심한 빌드 과정은 GitHub 호스팅 러너(CI)에서 수행하고 서버에는 실행 파일만 전달함.  
이 경우 메모리 피크는 신규 애플리케이션 실행 시점에만 일시적으로 발생하여 서버 부하를 최소화함.  


2) 이전 버전 프로세스 상존 및 일시적 Swap 허용
제한적 Swap 활용: 배포 정책을 트래픽이 낮은 시간대로 설정하고, Blue-Green 교차 시점인 약 5~10분 동안만 Swap 메모리를 통한 물리 RAM 임계치 초과를 허용함.  
리소스 조기 회수: 신규 버전의 안정성이 확인되면 즉시 구버전 프로세스를 종료하여, Swap 의존 시간을 최소화하고 서버를 평시 가용 상태로 복구함.  


---

## 4. CD 파이프라인 설계 및 명세

### 4.1 CD 파이프라인 다이어그램

<img width="761" height="1091" alt="최종본 drawio" src="https://github.com/user-attachments/assets/b4c52969-4630-4a29-b097-22ae4da9917e" />


색상/영역 | 설명 (다이어그램 내 텍스트) | 관련 기술 스택/환경
-- | -- | --
노란색 박스 | 시작지점 (개발 진행, pr 푸시) | github CLI / 개발 환경
하늘색 박스 | 애플리케이션 서버 내부 (스왑 증가, 포트 확인, 신규 버전 실행 등) | EC2 인스턴스 (Ubuntu), Bash Script (deploy.sh, swap_handler.sh)
보라색 박스 | CI/CD 플랫폼 (CI 수행, 이전 버전 프로세스 종료) | GitHub Actions Runner 환경 (appleboy/scp-action, appleboy/ssh-action 등)
빨간색 박스 | 실패 후처리/알람 (배포 실패 알림 및 롤백) | Nginx 웹서버, Discord Webhook
다이아몬드 | 조건부 판단/분기 (CI 성공 여부, 헬스 체크 성공 여부) | GitHub Actions (조건부), EC2 (헬스체크)
연두색 박스 | 배포 성공/완료 상태 (배포 성공 알림) | 최종 성공 알림 및 프로세스 종료

---

## 4.2 브랜치 전략 및 CD 트리거 정책
정책 세부화 필요

환경 (Target) | 트리거 조건 (Trigger) | 배포 방식 (Mode) | 비고
-- | -- | -- | --
개발 (Dev) | dev 브랜치에 Push 발생 시 | 전체 자동 배포 | 개발 인스턴스 즉시 반영 및 최신 코드 검증
운영 (Prod) | main 브랜치에 v 형식 태그 Push* 시 | 수동 승인 후 배포 | 승인권자의 최종 확인 후 운영 환경 스위칭

1. 개발 환경 
동작: dev 브랜치에 코드가 push되거나 PR이 머지되면 GitHub Actions가 즉시 실행
설정: on.push.branches: [dev]를 통해 개발용 EC2 인스턴스에 자동으로 빌드 및 배포를 수행
2. 운영 환경 
태그 기반 트리거: 실수로 main에 push하여 배포되는 사고를 방지하기 위해 on.push.tags: ['v*'] 조건만 허용 (예: v1.2.3)
수동 승인 제어:
GitHub Environments의 Deployment Protection Rules를 사용하여 지정된 관리자가 승인해야만 배포 스크립트가 실행
태그 생성 없이도 UI에서 특정 버전을 수동으로 즉시 배포하거나 롤백할 수 있는 유연성을 확보

---

## 5. 서비스별 CD 구성

| 서비스 | Blue 포트 | Green 포트 | 헬스체크 |
|--------|----------|-----------|----------|
| Backend(Spring) | 8081 | 8082 | /api/health |
| Frontend(정적 파일) | X | X | / |
| AI(FastAPI) | 8001 | 8002 | /ai/health |

---

## 6. 배포 실패 대응 전략

상황 | 대응 전략 | 세부 내용
-- | -- | --
빌드 실패 | 즉시 중단 | 모듈 중 하나라도 빌드 실패 시 프로세스 전면 중단 및 기존 환경 유지
헬스체크 실패 | Nginx 전환 중단 | Green 서버 응답 없을 시 Nginx 설정을 변경하지 않고 배포 종료
전환 후 오류 | 즉시 롤백 | Nginx를 이전 포트(Blue)로 재전환하고 심볼릭 링크 즉각 복구
이전 버전 유지 | 10분 대기 후 종료 | 배포 성공 후 10분간 Blue 프로세스를 유지하여 즉각적인 롤백 대비

1. 즉각적인 롤백 속도 확보 
- 배포 직후에는 헬스체크에서 발견되지 않은 잠재적 오류(사용자 대량 접속 시의 병목 등)가 나타날 수 있다.
- 이전 프로세스를 10분간 살려두면, 장애 발생 시 재빌드나 재기동 없이 Nginx 설정만 바꿔 1초 이내에 복구가 가능
2. 서버 리소스 효율화
- FE/BE/AI 세 모듈의 신구 버전을 동시에 무한정 띄워두는 것은 메모리 부족 위험을 초래할 수 있음
- 10분은 초기 사용자 모니터링 및 주요 지표 확인에 충분한 시간이며, 그 이후에는 구버전을 종료하여 서버 자원을 회수하는 것이 운영상 안정적이라 판단함
3. 사용자 세션 및 연결 유지 (Graceful Termination)
Nginx 전환 직후에도 기존 Blue 서버와 연결된 잔여 세션이 있을 수 있다.
최소 5분 이상의 유예 시간을 둠으로써 기존 연결이 자연스럽게 종료되도록 유도하여 사용자 경험을 보호  


[상세 대응 프로세스]
- 배포 완료: Nginx가 Green 포트를 가리키며 배포 성공.
- 안정화 모니터링: 10분간 에러 로그 및 트래픽 추이 감시.
- 리소스 회수: 10분 경과 후 문제가 없을 시 Blue 포트 프로세스를 종료
- 비상 상황: 10분 이내 장애 발생 시, GitHub Actions UI 혹은 수동 스크립트로 즉시 Nginx 포트를 Blue로 전환

---

## 8. 배포 스크립트 및 변수 관리

### 8.1 모듈별 배포 스크립트

#### 프론트엔드 CD 워크플로우
```yaml
name: frontend-cd
on:
  push:
    branches: [dev]
    tags: ["v*"]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ contains(github.ref, 'refs/tags/v') && 'prod' || 'dev' }}
    steps:
      - name: Download FE Artifact
        uses: actions/download-artifact@v4
        with:
          name: frontend-build
          path: ./artifact

      - name: Upload to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.FE_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "artifact/*"
          target: "/home/ubuntu/fe/incoming"
          strip_components: 1

      - name: Execute FE Deploy Script
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.FE_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: bash /home/ubuntu/fe/deploy.sh

      - name: Notify Discord
        if: always()
        run: |
          COLOR=${{ job.status == 'success' && '65280' || '16711680' }}
          STATUS=${{ job.status == 'success' && '✅ 성공' || '❌ 실패' }}
          curl -X POST -H "Content-Type: application/json" \
          -d '{
            "embeds": [{
              "title": "FRONTEND 배포 알림",
              "description": "상태: '"$STATUS"'\n브랜치: `${{ github.ref_name }}`\n[로그 확인](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})",
              "color": '"$COLOR"'
            }]
          }' ${{ secrets.DISCORD_WEBHOOK }}
```

#### 백엔드 CD 워크플로우 

```yaml
name: backend-cd
on:
  push:
    branches: [dev]
    tags: ["v*"]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ contains(github.ref, 'refs/tags/v') && 'prod' || 'dev' }}
    steps:
      - name: Download Artifact
        uses: actions/download-artifact@v4
        with:
          name: backend-jar
          path: ./artifact

      - name: Upload to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.BE_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "artifact/*.jar"
          target: "/home/ubuntu/be/incoming"
          strip_components: 1

      - name: Execute Deploy Script with Secrets
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.BE_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            # 시크릿 정보를 인자(Arguments)로 안전하게 전달
            bash /home/ubuntu/be/deploy.sh "${{ secrets.DB_PASSWORD }}" "${{ secrets.JWT_SECRET }}"

      - name: Notify Discord
        if: always()
        run: |
          STATUS="${{ job.status == 'success' && '✅ 성공' || '❌ 실패' }}"
          curl -X POST -H "Content-Type: application/json" \
          -d "{\"content\": \"**[BE] 배포 $STATUS**\n- 담당자: ${{ github.actor }}\n- 로그: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}\"}" \
          ${{ secrets.DISCORD_WEBHOOK }}
```

#### AI CD 워크플로우 

```yaml
name: ai-cd
on:
  push:
    branches: [dev]
    tags: ["v*"]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ contains(github.ref, 'refs/tags/v') && 'prod' || 'dev' }}
    steps:
      - name: Download AI Artifact
        uses: actions/download-artifact@v4
        with:
          name: ai-wheel
          path: ./artifact

      - name: Upload to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.AI_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "artifact/*.whl"
          target: "/home/ubuntu/ai/incoming"
          strip_components: 1

      - name: Execute AI Deploy Script with Secrets
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.AI_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            # 모델 API 키 등 시크릿 정보를 인자(Arguments)로 전달
            bash /home/ubuntu/ai/deploy.sh "${{ secrets.MODEL_API_KEY }}"

      - name: Notify Discord
        if: always()
        run: |
          STATUS="${{ job.status == 'success' && '✅ 성공' || '❌ 실패' }}"
          curl -X POST -H "Content-Type: application/json" \
          -d "{\"content\": \"**[AI] 배포 $STATUS**\n- 로그: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}\"}" \
          ${{ secrets.DISCORD_WEBHOOK }}
```

#### 프론트엔드 배포 스크립트

```bash
#!/bin/bash
set -e

# ===== 기본 설정 =====
BASE_DIR="/home/ubuntu/fe"
RELEASES_DIR="$BASE_DIR/releases"
INCOMING_DIR="$BASE_DIR/incoming"

CURRENT_LINK="$BASE_DIR/current"
PREVIOUS_LINK="$BASE_DIR/previous"

NEW_REL_NAME=$(date +%Y%m%d_%H%M%S)
NEW_REL_PATH="$RELEASES_DIR/$NEW_REL_NAME"

#!/bin/bash
set -e

BASE_DIR="/home/ubuntu/fe"
RELEASES_DIR="$BASE_DIR/releases"
INCOMING_DIR="$BASE_DIR/incoming"
CURRENT_LINK="$BASE_DIR/current"
PREVIOUS_LINK="$BASE_DIR/previous"

NEW_REL_NAME=$(date +%Y%m%d_%H%M%S)
NEW_REL_PATH="$RELEASES_DIR/$NEW_REL_NAME"

# 1. 환경 준비
mkdir -p "$RELEASES_DIR" "$INCOMING_DIR"

# 2. 파일 존재 여부 체크
if [ ! -d "$INCOMING_DIR" ] || [ -z "$(ls -A $INCOMING_DIR)" ]; then
  echo "Error: 배포할 파일이 Incoming 디렉토리에 없습니다."
  exit 1
fi

echo "Deploying version: $NEW_REL_NAME"

# 3. 배포 버전 생성 및 파일 이동
mkdir -p "$NEW_REL_PATH"
mv "$INCOMING_DIR"/* "$NEW_REL_PATH/"

# 4. 심볼릭 링크 교체 (Atomic Switching)
if [ -L "$CURRENT_LINK" ]; then
  ln -sfn "$(readlink -f "$CURRENT_LINK")" "$PREVIOUS_LINK"
fi
ln -sfn "$NEW_REL_PATH" "$CURRENT_LINK"

# 5. 권한 부여 및 Nginx 리로드
# 권한 문제는 배포 환경에 맞춰 조정 필요 (예: www-data 등)
sudo nginx -t && sudo nginx -s reload

# 6. 이전 릴리즈 정리 (최신 5개 유지)
(ls -dt "$RELEASES_DIR"/* | tail -n +6 | xargs rm -rf 2>/dev/null) || true

echo "FE Deploy Done: $NEW_REL_NAME"

```

#### 백엔드 배포 스크립트

```bash
#!/bin/bash
set -e

DB_PASSWORD=$1
JWT_SECRET=$2

BASE_DIR="/home/ubuntu/be"
RELEASES_DIR="$BASE_DIR/releases"
INCOMING_DIR="$BASE_DIR/incoming"
CURRENT_LINK="$BASE_DIR/current"
PREVIOUS_LINK="$BASE_DIR/previous"
PID_FILE="$BASE_DIR/app.pid"
TARGET_PORT="8080"

NEW_REL_NAME=$(date +%Y%m%d_%H%M%S)
NEW_REL_PATH="$RELEASES_DIR/$NEW_REL_NAME"

# 1. 환경 및 파일 준비
mkdir -p "$RELEASES_DIR" "$INCOMING_DIR"
if [ -z "$(ls -A $INCOMING_DIR/*.jar 2>/dev/null)" ]; then
  echo "Error: incoming에 JAR 파일이 없습니다."
  exit 1
fi

mkdir -p "$NEW_REL_PATH"
mv "$INCOMING_DIR"/*.jar "$NEW_REL_PATH/app.jar"

# 함수: 기존 프로세스 종료
stop_existing() {
    if [ -f "$PID_FILE" ]; then
        OLD_PID=$(cat "$PID_FILE")
        echo "Stopping PID: $OLD_PID"
        kill "$OLD_PID" 2>/dev/null || true
        sleep 5
    fi
    fuser -k $TARGET_PORT/tcp || true
    rm -f "$PID_FILE"
}

# 함수: 앱 기동 및 PID 기록
start_app() {
    local jar=$1
    local log=$2
    DB_PASSWORD=$DB_PASSWORD JWT_SECRET=$JWT_SECRET \
    nohup java -jar "$jar" --server.port=$TARGET_PORT > "$log" 2>&1 &
    echo $! > "$PID_FILE"
}

# 2. 기존 앱 종료 및 신규 앱 기동
stop_existing
start_app "$NEW_REL_PATH/app.jar" "$NEW_REL_PATH/app.log"
echo "New App Started (PID: $(cat $PID_FILE))"

# 3. Health Check
echo "Checking Health..."
for i in {1..12}; do
    if curl -s "http://localhost:$TARGET_PORT/api/health" | grep -q "UP"; then
        echo "Health Check Passed!"
        
        # 성공 시 링크 교체
        if [ -L "$CURRENT_LINK" ]; then
            ln -sfn "$(readlink -f "$CURRENT_LINK")" "$PREVIOUS_LINK"
        fi
        ln -sfn "$NEW_REL_PATH" "$CURRENT_LINK"

        # 릴리즈 정리 (최신 5개 유지)
        ls -dt "$RELEASES_DIR"/* | tail -n +6 | xargs rm -rf 2>/dev/null || true
        exit 0
    fi
    sleep 5
done

# 4. 실패 시 자동 롤백
echo "Health Check Failed. Rolling back..."
stop_existing

if [ -L "$PREVIOUS_LINK" ]; then
    PREV_PATH=$(readlink -f "$PREVIOUS_LINK")
    start_app "$PREV_PATH/app.jar" "$PREV_PATH/app_rollback.log"
    echo "Rollback to $PREV_PATH completed."
else
    echo "No previous version to rollback. Service is DOWN."
fi

exit 1

```

#### AI 배포 스크립트

```bash
#!/bin/bash
set -e
source /home/ubuntu/scripts/swap_handler.sh

MODEL_API_KEY=$1

BASE_DIR="/home/ubuntu/ai"
RELEASES_DIR="$BASE_DIR/releases"
INCOMING_DIR="$BASE_DIR/incoming"
CURRENT_LINK="$BASE_DIR/current"
PREVIOUS_LINK="$BASE_DIR/previous"
PID_FILE="$BASE_DIR/app.pid"
TARGET_PORT="8000" # 단일 포트로 고정 (빅뱅 방식)

NEW_REL_NAME=$(date +%Y%m%d_%H%M%S)
NEW_REL_PATH="$RELEASES_DIR/$NEW_REL_NAME"

increase_swap

# 1. 환경 및 파일 준비
mkdir -p "$RELEASES_DIR" "$INCOMING_DIR"
if [ -z "$(ls -A $INCOMING_DIR/*.whl 2>/dev/null)" ]; then
  echo "Error: incoming에 .whl 파일이 없습니다."
  decrease_swap
  exit 1
fi

mkdir -p "$NEW_REL_PATH"
mv "$INCOMING_DIR"/*.whl "$NEW_REL_PATH/"

# 2. 패키지 설치 (가상환경)
source "$BASE_DIR/venv/bin/activate"
pip install "$NEW_REL_PATH"/*.whl --force-reinstall

# 함수: 기존 프로세스 종료
stop_existing() {
    if [ -f "$PID_FILE" ]; then
        OLD_PID=$(cat "$PID_FILE")
        echo "Stopping AI process (PID: $OLD_PID)..."
        kill "$OLD_PID" 2>/dev/null || true
        sleep 5
    fi
    fuser -k $TARGET_PORT/tcp || true
    rm -f "$PID_FILE"
}

# 함수: 앱 기동 및 PID 기록
start_app() {
    local rel_path=$1
    local log_path=$2
    echo "Starting AI App at $rel_path"
    
    cd "$rel_path"
    MODEL_API_KEY=$MODEL_API_KEY \
    nohup uvicorn main:app --host 0.0.0.0 --port $TARGET_PORT > "$log_path" 2>&1 &
    
    local new_pid=$!
    echo $new_pid > "$PID_FILE"
    echo "AI App started with PID: $new_pid"
}

# 3. 기존 버전 종료 및 신규 버전 기동
stop_existing
start_app "$NEW_REL_PATH" "$NEW_REL_PATH/app.log"

# 4. Health Check
echo "Waiting for AI health check..."
for i in {1..12}; do
    # API 경로에 맞춰 /ai/health 또는 /health 확인
    if curl -s "http://localhost:$TARGET_PORT/ai/health" | grep -q "UP" || curl -s "http://localhost:$TARGET_PORT/ai/health"; then
        echo "Health check passed!"
        
        # 성공 시 링크 교체
        if [ -L "$CURRENT_LINK" ]; then
            ln -sfn "$(readlink -f "$CURRENT_LINK")" "$PREVIOUS_LINK"
        fi
        ln -sfn "$NEW_REL_PATH" "$CURRENT_LINK"

        # 정리 (최신 5개 유지)
        ls -dt "$RELEASES_DIR"/* | tail -n +6 | xargs rm -rf 2>/dev/null || true
        
        decrease_swap
        echo "AI Deploy Done: $NEW_REL_NAME"
        exit 0
    fi
    echo "Retry health check ($i/12)..."
    sleep 5
done

# 5. 실패 시 자동 롤백
echo "!!!! Health check FAILED. Starting Rollback !!!!"
stop_existing

if [ -L "$PREVIOUS_LINK" ]; then
    PREV_PATH=$(readlink -f "$PREVIOUS_LINK")
    echo "Rolling back to: $PREV_PATH"
    start_app "$PREV_PATH" "$PREV_PATH/app_rollback.log"
else
    echo "No previous version found. AI Service is DOWN."
fi

decrease_swap
exit 1

```

<details>
<summary>블루 그린 시 스왑관리, 현재는 BigBang/Re-Create방향으로 진행</summary>

#### 스왑 관리

#### 스왑 메모리 생성 스크립트

```bash
# 1. 4GB 크기의 스왑 파일 생성
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile

# 2. 스왑 활성화
sudo swapon /swapfile

# 3. 부팅 시 자동 적용
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

#### 배포상태에 따른 스왑 관리 함수화

```bash
#!/bin/bash
COUNT_FILE="/tmp/deploy_count"
LOCK_FILE="/tmp/deploy_swap.lock" # 락 파일 추가

increase_swap() {
    # 200번 파일 디스크립터로 락을 잡음 (Lock 획득 대기)
    exec 200>$LOCK_FILE
    flock -x 200

    local current_count=$(cat $COUNT_FILE 2>/dev/null || echo 0)
    
    if [ "$current_count" -eq 0 ]; then
        sudo sysctl vm.swappiness=60
        echo "[SWAP] First job: Swappiness set to 60"
    fi
    
    echo $((current_count + 1)) > $COUNT_FILE
    
    # Lock 해제
    flock -u 200
}

decrease_swap() {
    exec 200>$LOCK_FILE
    flock -x 200

    local current_count=$(cat $COUNT_FILE 2>/dev/null || echo 0)
    local new_count=$((current_count - 1))
    [ $new_count -lt 0 ] && new_count=0
    
    echo $new_count > $COUNT_FILE

    if [ "$new_count" -eq 0 ]; then
        sudo sysctl vm.swappiness=1
        echo "[SWAP] All jobs done: Swappiness set to 1"
    fi
    
    flock -u 200
}
```

</div>
</details>

### 8.2 모듈별 시크릿 정보

Secret 항목 명칭 | 내용 및 용도 | 비고
-- | -- | --
SSH_PRIVATE_KEY | EC2 접속을 위한 SSH Private Key (PEM) | 배포 유저 권한
BE_HOST / FE_HOST / AI_HOST | 각 서비스가 배포될 서버의 퍼블릭 IP/도메인 | 단일 서버 시 동일 IP
DEPLOY_USER | 서버 접속용 계정명 (예: ubuntu 또는 deploy-user) | 최소 권한 권장
DISCORD_WEBHOOK | 배포 결과 알림 전송을 위한 Discord 채널 웹훅 URL | 성공/실패 가시성
DB_PASSWORD | 운영 데이터베이스(MySQL) 접속 비밀번호 | BE 런타임 주입
JWT_SECRET | Backend 인증용 JWT 서명 키 | BE 런타임 주입
VITE_API_URL | Frontend가 참조할 API 서버 주소 | FE CI 빌드 시 주입
MODEL_API_KEY | AI 모델 외부 API 연동을 위한 인증 키 | AI 런타임 주입

#### 저장 방법
Secrets 관리: SSH Private Key, 데이터베이스 비밀번호, JWT Secret 런타임 및 컨테이너 업 시점에 들어가는 민감한 정보는 git Secrets을 통해 암호화 해서 저장합니다. 

---

## 9. 롤백 전략
본 시스템은 Blue-Green 배포 구조와 릴리즈 디렉토리 기반 버전 관리를 통해 배포 실패 및 운영 중 장애 발생 시 신속한 롤백이 가능하도록 설계되었다.  
모든 서비스는 이전 안정 버전을 유지하며, 배포 실패 시 서비스 중단 없이 이전 상태를 유지하거나 즉시 복구할 수 있다.  


### 9.1 롤백 정의

롤백이란 신규 버전 배포 이후 안정성 검증 단계에서 문제가 감지되었을 경우, 신규 프로세스를 트래픽에 노출하지 않고 이전 안정 버전을 유지하거나, 이미 전환된 경우에는 이전 릴리즈로 트래픽 경로를 복구하는 절차를 의미한다.  

### 9.2 릴리즈 관리 구조

각 서비스는 배포 시점마다 releases 디렉토리에 버전별 아티팩트를 보관한다.

##### Frontend  
정적 HTML, CSS, JavaScript 빌드 결과물

##### Backend  
빌드된 JAR 파일

##### AI  
빌드된 WHL 패키지

현재 서비스는 current 심볼릭 링크 또는 활성 포트를 통해 실제 사용자 트래픽이 참조하는 버전을 결정한다.

### 9.3 자동 롤백 (Fail-safe 구조)  

신규 버전 배포 후 헬스체크에 실패할 경우 신규 프로세스는 트래픽에 노출되지 않는다.  
  
헬스체크는 프로세스 기동 직후 수행되며 지정된 시간 내 정상 응답을 반환하지 못할 경우 해당 프로세스는 종료된다.  

이 과정에서 트래픽 전환이 이루어지지 않으므로 결과적으로 이전 안정 버전이 유지된다.  

### 9.4 헬스체크 기준 및 수행 시점  

헬스체크는 배포 스크립트 내부에서 수행되며 신규 프로세스 기동 이후 트래픽 전환 이전 단계에서 실행된다.
  
헬스체크 기준은 다음과 같다.  
  
- 헬스체크 엔드포인트에 대한 HTTP 200 응답 여부   

- 응답 지연 시간 기준 초과 여부  

- 프로세스 정상 기동 여부  

헬스체크는 일정 시간 간격으로 반복 수행되며 기준을 만족하지 못할 경우 배포는 실패로 판단된다.  

### 9.5 수동 롤백  

운영 중 장애 또는 성능 저하가 감지될 경우 운영자는 수동 롤백을 수행할 수 있다.  

수동 롤백은 이전 릴리즈 아티팩트를 사용하여 프로세스를 재기동하는 방식으로 수행된다.  

- Frontend
previous 릴리즈를 가리키도록 current 심볼릭 링크를 되돌린 후 Nginx reload 수행 
  
- Backend  
previous 릴리즈가 가리키는 아티팩트를 기준으로프로세스를 재기동하고 트래픽 경로를 복구한다.  


- AI
previous 릴리즈가 가리키는 아티팩트를 기준으로프로세스를 재기동하고 트래픽 경로를 복구한다.  


---

## 10. 배포 후 알림 및 도메인 연결 유지

### 10.1 배포 결과 알림

- 모든 CD 워크플로우는 배포 성공 또는 실패 여부를  
  GitHub Actions 실행 결과를 기반으로 Discord(Webhook)를 통해 알림 전송한다.
- 이를 통해 배포 상태를 즉시 인지하고, 문제 발생 시 빠른 대응이 가능하다.

### 10.2 도메인 및 트래픽 처리 방식

- 도메인은 항상 Nginx가 바라보는 Active(Blue 또는 Green) 인스턴스에 연결된다.
- 배포 시 DNS 변경은 발생하지 않으며,  
  트래픽 전환은 Nginx upstream 설정 변경 및 reload를 통해 수행된다.
- 이로 인해 배포 중에도 사용자 접근은 끊기지 않는다.

---

## 11. CD 단계별 역할 및 흐름 정리

본 프로젝트는 소규모 팀 및 MVP 단계 운영을 고려하여  
역할을 최소화하되, 배포 안정성을 확보할 수 있도록 CD 단계를 정의한다.

### 11.1 단계별 흐름

| 단계 | 작업 내용 | 주요 담당자 | 세부 설명 | 관련 브랜치 |
|---|---|---|---|---|
| 1단계 | 기능 개발 | FE / BE / AI 개발자 | 각 기능은 `feature/*` 브랜치에서 독립적으로 개발한다. 기능 단위 분리를 통해 병합 충돌을 최소화한다. | feature/* |
| 2단계 | 기능 통합 및 개발 배포 | 개발자 | 기능 개발 완료 후 `dev` 브랜치로 PR을 생성하고 리뷰 후 병합한다. 병합 즉시 개발 서버에 자동 배포된다. | dev |
| 3단계 | 통합 테스트 및 검증 | 개발자 | dev 환경에서 API 연동, 주요 사용자 플로우, 기본 성능을 중심으로 통합 테스트를 수행한다. | dev |
| 4단계 | 운영 배포 승인 | 개발자 또는 담당자 | dev에서 충분한 검증이 완료되면 `main` 브랜치로 병합한다. 이후 릴리즈 태그(v*)를 생성하여 운영 배포를 승인한다. | main |
| 5단계 | 운영 배포 | GitHub Actions | 태그 기반 수동 승인(`workflow_dispatch`)을 통해 운영 환경에 배포한다. 배포 실패 시 자동 또는 수동 롤백이 가능하다. | main + v* |

### 11.2 전략적 의도

- dev 환경을 통합 테스트 환경으로 활용하여 불필요한 인프라 및 운영 비용을 줄였다.
- 운영 배포는 반드시 수동 승인 과정을 거치도록 설계하여 실수로 인한 배포를 방지한다.
