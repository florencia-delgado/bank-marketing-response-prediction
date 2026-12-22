# Who should we call first? Predicting response to a bank marketing campaign

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/florencia-delgado/bank-marketing-response-prediction/blob/main/bank_marketing_response_prediction.ipynb)

**Question:** Can we rank bank customers by their probability of subscribing to a term deposit *before* calling them, so the marketing team contacts the most promising customers first?

## Data

[UCI Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing) (Moro, Rita & Cortez) — direct phone marketing campaigns of a Portuguese bank, 2008–2010. Licence: CC BY 4.0. 41,188 contacts, 11.3% subscribed. The notebook downloads the data automatically into `data/`; the raw file is not committed to the repo.

## Methods

- Data-quality checks: duplicates, `unknown` categories (up to 20.9% in `default`), target imbalance.
- EDA: response rate by previous campaign outcome, month, age group and job.
- **Leakage control:** `duration` (call length) is the strongest predictor but is only known after the call, so it is excluded. `pdays = 999` ("never contacted before") is turned into a flag plus a capped value.
- Stratified train/validation/test split (60/20/20), one-hot encoding, scaling, class weighting.
- Logistic Regression vs Random Forest (300 trees), evaluated as classifiers and as a targeting tool: precision@top-10%, recall@top-10% and lift.

## Key results (held-out test set, 8,238 contacts)

| Model | ROC-AUC | Precision@0.5 | Recall@0.5 | Precision@top-10% | Recall@top-10% | Lift@top-10% |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.801 | 0.361 | 0.641 | 0.493 | 0.438 | 4.37 |
| **Random Forest** | **0.814** | **0.423** | **0.619** | **0.521** | **0.462** | **4.62** |

- Calling only the Random Forest's top 10% converts at **52.1%**, vs an 11.3% overall response rate — **4.62x lift** — and captures **46.2% of all subscribers** with 90% fewer calls.
- Customers who subscribed in a previous campaign respond at **65.1%**, vs 8.8% for never-contacted customers.
- Top drivers: macro-economic indicators (Euribor, employment variation, number of employees), previous campaign outcome, age and contact type.

## Business recommendations

Rank customers before each campaign and call in ranked order; prioritise past subscribers as their own segment; test shifting call volume toward higher-converting months; never use call duration in targeting models; monitor precision@top-10% per campaign and retrain when macro conditions change.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook bank_marketing_response_prediction.ipynb
```

In Google Colab, open the badge above and run all cells (no install needed). Locally: run all cells; data downloads automatically and charts are written to `charts/`.

## Limitations

One Portuguese bank, 2008–2010 crisis-era data — absolute numbers will not transfer directly to today, and the model leans on macro indicators. No customer ID, so repeat contacts may appear in several rows; a time-based split would be stricter. No cost/revenue data, so the 10% contact fraction is illustrative rather than profit-optimised.
