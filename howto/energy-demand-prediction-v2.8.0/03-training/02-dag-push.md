# 3-2. DAG 파일 등록 {#dag-push}

`dag/energy.py` 파일을 Gitea 저장소에 push하면 Airflow가 에너지 수요 예측 학습 파이프라인을 실행하는 DAG를 자동으로 인식합니다.  

!!! note "Gitea 저장소의 airflow-dags 폴더"
     프로젝트 별로 Gitea에 저장소(레포)가 생성되고, airflow-dags 폴더(`<your-project-id>/airflow-dags`)가 자동으로 만들어지며, git-sync가 5초마다 airflow-dags 폴더의 변경 사항을 확인하고 Airflow에 반영합니다.

## Gitea 저장소 확인

터미널 작업에 앞서 저장소가 만들어졌는지 확인합니다.

1. `https://gitea.<your-runway-domain>`에 접속합니다.
2. **로그인** > **Sign in with keycloak**을 클릭하고 Runway 계정으로 로그인합니다.
3. 오른쪽 **저장소** 탭에 `<your-project-id>/airflow-dags` 저장소가 있는지 확인합니다.

![Gitea 저장소의 airflow-dags 폴더](../assets/screens/03-02-gitea-repo_v240.png)

---

## DAG 파일 push

`dag/energy.py`는 수정 없이 그대로 push합니다. 자격 증명과 환경 값은 OpenBao가 자동으로 주입합니다.

아래 명령에는 자리표시자가 있습니다. **터미널에 붙여넣기 전에 `<your-...>` 를 본인 값으로 바꿉니다.**  
0-1 단계 수행 시, 체크리스트에 적어 둔 값입니다.

| 자리표시자 | 넣을 값 |
|-----------|--------|
| `<your-gitea-username>` | Gitea 사용자명 |
| `<your-gitea-email>` | 커밋 작성자로 쓸 이메일 (Gitea 계정 이메일 권장) |
| `<your-gitea-pat>` | Gitea 개인 액세스 토큰 |
| `<your-runway-domain>` | Runway 플랫폼 도메인 |
| `<your-project-id>` | 프로젝트 ID |

```bash title="DAG 파일 Gitea 등록 - Code Server 터미널"
cd ~

# git author 정보 등록 (최초 1회)
git config --global user.name  "<your-gitea-username>"
git config --global user.email "<your-gitea-email>"

# airflow-dags 레포 클론
git clone "https://<your-gitea-username>:<your-gitea-pat>@gitea.<your-runway-domain>/<your-project-id>/airflow-dags.git"
cd airflow-dags

# DAG 파일 복사 (수정 없이 그대로)
cp ~/energy-demand-prediction/energy/dag/energy.py .

git add energy.py
git commit -m "feat: add energy demand prediction DAG"
git push
```

![Code Server 터미널에서 DAG 파일 Gitea 등록](../assets/screens/03-02-dag-push_v240.png)

---

## DAG 인식 확인


Gitea에 push된 파일은 git-sync가 자동으로 Airflow에 동기화합니다. 약 5초 뒤 Airflow UI에서 DAG가 나타납니다.

1. `https://<your-airflow-hostname>.<your-runway-domain>`에 접속합니다.
2. 잠시 대기합니다 (git-sync 주기 5초).
3. DAG 목록에 `energy_demand_prediction_<your-project-id>`가 나타납니다.

![DAG 목록에서 DAG 확인](../assets/screens/03-02-dag-list_v240.png)

!!! tip "DAG가 보이지 않는다면"

    Gitea 웹 UI에서 `airflow-dags` 레포의 `main` 브랜치에 `energy.py`가 있는지 확인합니다.  
    파일이 없으면 Code Server 터미널에서 push가 정상적으로 되었는지 확인합니다.

    - 접속 주소: `https://gitea.<your-runway-domain>/<your-project-id>/airflow-dags/`
    
    ![gitea에서 push 확인](../assets/screens/03-02-dag-push-check-in-gitea_v240.png)

---

:octicons-arrow-right-24: 다음 단계: **[3-3. DAG 실행 및 모니터링](03-dag-anatomy.md)**
