# Homework 3 | Survival Analysis

This repo studies customer churn in a telco dataset (1000 subscribers) with survival analysis.

## What is inside
- `survival_analysis.ipynb` – full code and report: AFT models (Weibull, Log-Normal, Log-Logistic, Exponential), model comparison, survival curves, final model with significant features, CLV per customer and by segment, and the retention budget.
- `report.md` – the short written report.
- `telco.csv` – the dataset.
- `survival_curves.png`, `clv_segments.png` – saved plots.
- `requirements.txt` – Python packages.

## Main results
- Final model: **Log-Normal AFT** (lowest AIC/BIC, highest concordance).
- Significant features: age, address, marital status, voice, internet, customer category.
- About 200 subscribers (20%) are at risk of churning within a year; suggested annual retention budget is about 242,600 per 1000 subscribers.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook survival_analysis.ipynb
```
