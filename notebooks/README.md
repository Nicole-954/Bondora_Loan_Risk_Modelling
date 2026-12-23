# Notebook order

Run the notebooks from the repository root or from this directory:

1. `01_data_preprocessing.ipynb`
2. `02_exploratory_analysis.ipynb`
3. `03_model_training.ipynb`

Each notebook resolves the repository root automatically and uses the
`data/` and `reports/` directories. The notebooks use the standard `python3`
kernel name so they are not tied to the original author's local Conda
environment.

After the three notebooks, run the split comparison from the repository root:

```bash
python src/evaluate_split_comparison.py
```

The script compares a stratified random split with a chronological split
(training before 2019 and testing from 2019 onward), checks test-label
prevalence, and runs an ablation that removes the four one-hot field groups
whose missingness changes in 2017. Result tables and figures are written to
`reports/`; the combined ablation table is
`reports/tables/proxy_ablation_summary.csv`. The public summaries report mean
and sample standard deviation across seeds 42–46; seed-level outputs are kept
in files ending with `_by_seed.csv`.
