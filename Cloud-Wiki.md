# ☁️ Cloud Wiki

## 설계 문서
### 1단계: [Big Bang 방식 수작업 배포](https://github.com/100-hours-a-week/12-codoc-12-wiki/wiki/Cloud-Stage-1)
### 2단계: [CI(지속적 통합) 파이프라인 구축](https://github.com/100-hours-a-week/12-codoc-12-wiki/wiki/Cloud-Stage-2)
### 3단계: [CD(지속적 배포) 파이프라인 구축](https://github.com/100-hours-a-week/12-codoc-12-wiki/wiki/Cloud-Stage-3)
### 4단계: [Docker 컨테이너화 배포](https://github.com/100-hours-a-week/12-codoc-12-wiki/wiki/Cloud-Stage-4-%E2%80%90-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)
### 5단계: [Kubeadm 오케스트레이션](https://github.com/100-hours-a-week/12-codoc-12-wiki/wiki/Cloud-Stage-5)
### 6단계: [Kubernetes(AWS ECS or EKS)기반 배포 자동화](https://github.com/100-hours-a-week/12-codoc-12-wiki/wiki/Cloud-Stage-6)

## 개발 문서
#### 1단계: 기반 구축 및 VM 배포 (2주동안 진행)
> 핵심 목표: 가상머신(VM) 환경에서의 수동/자동 배포 흐름 이해 및 기초 인프라 자동화하기

### 1. 초기 구축
### M1: 빅뱅 배포 구현 (VM 환경에서의 애플리케이션 실행)
### M2: 빅뱅 배포용 CI/CD 파이프라인 구현 (기본 자동화)
### M3: IaC 를 활용한 인프라(VPC, EC2, SG) 변환

### 2. 안정성 및 검증
### M4: [SLI/SLO 설계 문서화 및 CD 검증 (기본 성능 요구사항 검증)](https://github.com/100-hours-a-week/12-codoc-12-wiki/wiki/M4:-SLI-SLO-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C%ED%99%94-%EB%B0%8F-CD-%EA%B2%80%EC%A6%9D-(%EA%B8%B0%EB%B3%B8-%EC%84%B1%EB%8A%A5-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EA%B2%80%EC%A6%9D))
### M5: 수동 롤백 프로세스 정립 및 장애 알림 시스템 구축
### M6: 부하 테스트 시나리오 설계, 구현 및 문서화

### 3. 1차 배포 및 분석
### M7: E2E 테스트 시나리오 설계 (Tool 선정 ~ 시나리오 구현) 및 문서화
### M8: 1차 배포 완료 -> 오픈 후 이슈 리포트, 병목 지점 파악, 비용 예측 리포트 작성