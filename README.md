# Credit EDA Case Study — Loan Defaulter Analysis

Exploratory Data Analysis (EDA) on a consumer-lending dataset to identify the
attributes that drive loan default risk, so a lending company can make
better approve/reject decisions.

## Business Problem

A consumer finance company lends to urban customers. Two risks are tied to
every approval decision:

- Rejecting an applicant who **would have repaid** → lost business.
- Approving an applicant who **defaults** → financial loss.

The goal of this analysis is to find the **driver variables** — the client
and loan attributes that most strongly separate defaulters (`TARGET = 1`)
from non-defaulters (`TARGET = 0`) — using EDA techniques alone (no
modeling).

## Dataset

| File | Description |
|---|---|
| `data/application_data.csv` | Client info at the time of loan application (incl. `TARGET`) |
| `data/previous_application.csv` | Each client's previous loan application history |
| `data/columns_description.csv` | Data dictionary for every column |

> This repo ships a reduced sample (~5,000 rows) of the original Home
> Credit-style dataset so the notebook runs fast and stays under GitHub's
> file size limits. Column structure matches the full dataset.

## Project Structure

```
credit-eda-case-study/
├── data/
│   ├── application_data.csv
│   ├── previous_application.csv
│   └── columns_description.csv
├── notebooks/
│   └── credit_eda.ipynb        # main analysis notebook
├── images/                     # exported plots (used below)
├── requirements.txt
└── README.md
```

## How to Run

```bash
git clone <your-repo-url>
cd credit-eda-case-study
python -m venv venv && source venv/bin/activate   # optional
pip install -r requirements.txt
jupyter notebook notebooks/credit_eda.ipynb
```

## Approach

1. **Data understanding** — shape, dtypes, target imbalance.
2. **Data cleaning** — dropped columns with >40% missing values, imputed the
   rest (median for numeric, mode for categorical), fixed the
   `DAYS_EMPLOYED = 365243` placeholder anomaly, capped `AMT_INCOME_TOTAL`
   outliers at the 99th percentile.
3. **Univariate analysis** — distribution of key categorical and numerical
   variables.
4. **Segmented / bivariate analysis** — comparing distributions across
   `TARGET = 0` vs `TARGET = 1`.
5. **Correlation analysis** — numeric features most correlated with `TARGET`.
6. **Merge with previous applications** — checked whether prior application
   outcomes (Approved / Refused / Cancelled) relate to current default risk.

## Key Findings

- **Target is imbalanced**: ~92% non-defaulters vs ~8% defaulters — all
  comparisons were done on proportions, not raw counts.
- **Gender**: default rate is **9.7% for male** applicants vs **6.7% for
  female** applicants in this sample.
- **Income type**: `Working` and `Unemployed` applicants default more often
  than `Pensioner` or `State servant` applicants.
- **Education**: lower education levels trend toward higher default rates
  than `Higher education`.
- **Age**: `YEARS_BIRTH` is negatively correlated with default — younger
  applicants default more often.
- **External credit scores** (`EXT_SOURCE_2`, `EXT_SOURCE_3`) are the
  strongest numeric correlates of `TARGET` in the dataset, confirming
  external bureau scores carry real predictive signal.
- **Previous application outcome**: clients previously **Approved** showed
  a 0% default rate in this sample, while clients previously **Refused**
  (11.1%) or **Canceled** (16.7%) skewed towards higher current default
  risk — prior outcome is a useful risk signal.

*(Exact percentages reflect this sample and are directional, not
population-level statistics — see the notebook's conclusion for caveats.)*

## Sample Visuals

| | |
|---|---|
| ![Target imbalance](images/target_imbalance.png) | ![Missing values](images/missing_values.png) |
| ![Default rate by category](images/default_rate_categorical.png) | ![Correlation heatmap](images/correlation_heatmap.png) |

## Recommendation

Weight income type, education, age, external bureau scores, and previous
application history in the risk-scoring process. Flag younger, lower-income,
`Working`-category applicants with a history of refused/canceled
applications for closer manual review before approval.

## Tech Stack

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter

## Author

Aadesh Meshram — B.Tech Biotechnology Engineering, NIT Raipur
