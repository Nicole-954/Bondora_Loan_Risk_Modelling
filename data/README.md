# Data layout

The dataset and generated matrices are intentionally excluded from Git because
several files exceed GitHub's 100 MB per-file limit. They may also be subject to
the original data provider's redistribution terms.

Bondora has described its loan dataset as a CSV available through its Public
Reports service:
https://bondora.com/bg/blog/understanding-detailed-borrower-loan-data-bondora/

Place the files as follows before running the notebooks:

```text
data/
├── raw/
│   └── LoanData_Bondora.csv
├── interim/
│   └── loan_for_eda.csv
└── processed/
    ├── cleaned_loan_data.csv
    ├── X_cleaned.pkl
    └── y_cleaned.pkl
```

Only `data/raw/LoanData_Bondora.csv` is required initially. The preprocessing
and EDA notebooks generate the remaining files.

Expected raw snapshot used in this project:

- Rows: 179,235
- Columns: 112
- `ReportAsOfEOD`: 2021-07-20 for every row
- Application-date range: 2009-02-21 to 2021-07-19

Do not commit the CSV or pickle files. The `.gitignore` rules keep them local.
