# 2025 Machine Learning Competition · 수퍼노바조

2025 ML Competition에서 수퍼노바조가 진행한 정형 데이터 회귀 프로젝트입니다. 수치형·범주형 특성과 타임스탬프를 사용해 `target_reg`를 예측했습니다. 대회 평가 지표는 **RMSE**이며 낮을수록 좋습니다.

[최종 발표 자료 (PDF)](presentation/supernova-final.pdf)

## 실험 결과와 코드

최고 대시보드 RMSE는 **156.2791**입니다. 최종 발표 표지에는 이 성적이 Public 리더보드 4위로 기록되어 있습니다. 아래 1등과 3등은 수퍼노바조 내부 실험 순위입니다.

| 팀 내 순위 | 모델 | 발표 자료의 대시보드 RMSE | 노트북 | 대회 제출 파일 |
| --- | --- | ---: | --- | --- |
| 1등 | AutoGluon | 156.2791 | [AutoGluon](notebooks/rank-01-autogluon.ipynb) | [AutoGluon CSV](submissions/final_submission_3cols_autogluon.csv) |
| 3등 | CatBoost | 156.7042 | [CatBoost](notebooks/rank-03-catboost.ipynb) | [CatBoost CSV](submissions/submission_catboost_kfold.csv) |
| — | LightGBM 베이스라인 | — | [LightGBM](notebooks/baseline-lightgbm.ipynb) | — |

- **AutoGluon**은 학습 데이터의 평균·최빈값으로 결측치를 채우고, 순서 인코딩과 표준화를 적용합니다. `best_quality` 프리셋과 5-fold 배깅, 스태킹을 사용하며 학습 시간 제한은 12,000초입니다.
- **CatBoost**는 타임스탬프에서 시간 특성을 추출하고 범주형 변수를 모델에 직접 전달합니다. 제공된 노트북은 고정 하이퍼파라미터로 5개 fold를 학습한 뒤 테스트 예측을 평균합니다. 발표 PDF 8쪽에는 Grid/Random Search가 설명되어 있고, 코드 예시는 `LGBMRegressor`를 사용합니다. 표의 156.7042는 발표 대시보드 기록이며 노트북은 fold별 검증 RMSE를 출력합니다.

## 대회 데이터

`2025_ML_Competition/data`에 있던 원본 CSV 세 개를 그대로 보관했습니다. 행 수는 헤더를 제외한 실제 파일 기준입니다. 발표 자료의 테스트 행 수 표기는 10,000행입니다.

| 파일 | 행 수 | 내용 |
| --- | ---: | --- |
| [train.csv](data/train.csv) | 45,000 | `id`, `timestamp`, `num_1`–`num_10`, `cat_1`–`cat_5`, `target_reg` |
| [test.csv](data/test.csv) | 5,000 | 학습 데이터와 동일한 입력 열 |
| [sample_submission.csv](data/sample_submission.csv) | 5,000 | `id`, `predict_reg`가 들어 있는 대회 제공 양식 |

두 대회 제출 파일은 원본 형식인 `id,predict_reg,y_pred`를 사용합니다. `predict_reg`는 자리 표시용 0이고, 실제 예측값은 `y_pred`에 들어 있습니다.

## 실행

Python 3.12 가상환경에서 저장소 루트를 열고 실행할 모델에 맞는 파일을 설치합니다.

```bash
# AutoGluon
python -m pip install -r requirements/autogluon.txt

# CatBoost 및 LightGBM 베이스라인
python -m pip install -r requirements/boosting.txt

python -m jupyterlab
```

JupyterLab에서 해당 노트북을 열고 **Run All Cells**를 실행합니다. 코드가 `data/`에서 입력을 읽고 새 예측 CSV와 학습 산출물을 `outputs/`에 저장합니다. 대회 당시 제출 파일은 `submissions/`에 보관되어 있습니다.
