# 1단계. 개발 환경 설정

이 단계에서 두 가지를 준비합니다.

1. **공용 PVC 생성** — PVC(Persistent Volume Claim)는 여러 앱이 함께 사용하는 파일 저장 공간입니다. Code Server, 학습 Pod, 추론 엔드포인트가 모두 같은 PVC를 통해 데이터셋과 모델 아티팩트(학습 결과 파일)를 주고받습니다.
2. **Code Server 앱 템플릿 배포** — 0단계에서 등록한 자격 증명이 Agent Injector를 통해 Pod에 자동 마운트되는지 실제로 검증합니다. 이 주입 방식이 이후 Airflow, GUI에도 동일하게 적용됩니다.

## 이 단계에서 하는 일

| 하위 페이지 | 내용 |
|------------|------|
| **1-1. 볼륨(PVC) 생성** | Runway 스토리지에서 공용 ReadWriteMany 볼륨 만들기 |
| **1-2. Code Server 배포** | 앱 템플릿 폼으로 Code Server 배포 — OpenBao 자격 증명과 공유 볼륨 연결 |
| **1-3. 자격 증명·볼륨(PVC) 확인** | `/vault/secrets/energy.env` 주입과 `/mnt/data` 마운트 검증 |
