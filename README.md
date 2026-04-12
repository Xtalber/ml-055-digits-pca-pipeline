# Handwritten Digits — PCA Dimensionality Pipeline

Optical Character Recognition: Principal Component Analysis feature compression before classification/regression on the Handwritten Digits dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`ExtraTrees`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.8667, f1=0.8636 |
| RandomForest | accuracy=0.8972, f1=0.8957 |
| ExtraTrees | accuracy=0.9278, f1=0.9273 |
| HistGradientBoosting | accuracy=0.9083, f1=0.9062 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-04-19`) represent a synthetic retrospective demonstration timeline.
