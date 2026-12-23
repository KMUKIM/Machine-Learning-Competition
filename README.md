# 2025 Machine Learning Competition

This project predicts a continuous target, `target_reg`, from numerical features, categorical features, and timestamps. The competition used root mean squared error (RMSE) as its evaluation metric.

The best submission achieved a **public leaderboard RMSE of 156.2791**, placing **4th** on the public leaderboard as reported in the final presentation.

Final presentation PDFs · [English translation](presentation/final-presentation-en.pdf) · [Original Korean](presentation/final-presentation.pdf)

## Models and results

| Rank within the team | Model | Reported leaderboard RMSE | Notebook | Competition submission |
| --- | --- | ---: | --- | --- |
| 1st | AutoGluon | 156.2791 | [AutoGluon](notebooks/rank-01-autogluon.ipynb) | [AutoGluon CSV](submissions/final_submission_3cols_autogluon.csv) |
| 3rd | CatBoost | 156.7042 | [CatBoost](notebooks/rank-03-catboost.ipynb) | [CatBoost CSV](submissions/submission_catboost_kfold.csv) |
| — | LightGBM baseline | — | [LightGBM](notebooks/baseline-lightgbm.ipynb) | — |

- **AutoGluon** imputes missing values using training-set means and modes, applies ordinal encoding and standardization, and uses the `best_quality` preset with five-fold bagging and stacking. The training time limit is 12,000 seconds.
- **CatBoost** extracts time features from timestamps and passes categorical features directly to the model. The notebook trains five models with fixed hyperparameters, reports the validation RMSE for each fold, and averages the test predictions. Slide 8 discusses grid and random search and shows a separate LightGBM example.

## Dataset

The repository contains the three original competition CSV files. Counts below come from the CSVs and exclude headers. The dataset summary in the final presentation lists 10,000 test rows.

| File | Rows | Contents |
| --- | ---: | --- |
| [train.csv](data/train.csv) | 45,000 | `id`, `timestamp`, `num_1` to `num_10`, `cat_1` to `cat_5`, and `target_reg` |
| [test.csv](data/test.csv) | 5,000 | The same input columns as the training set |
| [sample_submission.csv](data/sample_submission.csv) | 5,000 | Competition template with `id` and `predict_reg` |

The archived submissions use the original three-column format. The `predict_reg` column contains placeholder zeros, and `y_pred` contains the model predictions.

## Run the notebooks

From the repository root, install the dependencies for the notebook you want to run in a Python 3.12 virtual environment.

```bash
# AutoGluon
python -m pip install -r requirements/autogluon.txt

# CatBoost and the LightGBM baseline
python -m pip install -r requirements/boosting.txt

python -m jupyterlab
```

Open the notebook in JupyterLab and select **Run All Cells**. The notebooks read from `data/` and write new predictions and training outputs to `outputs/`. The original competition submissions are stored in `submissions/`.
