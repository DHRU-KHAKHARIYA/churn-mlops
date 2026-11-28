# churn-mlops

Customer churn model for TelcoNova, rebuilt from a notebook into a reproducible package.

## Quick start

```bash
make install   # install the locked environment (uv sync)
make data      # generate data/raw/customers.csv (seed 42)
make train     # clean, split, train and evaluate; saves models/model.joblib
```

Without `make` (Windows PowerShell):

```powershell
uv sync
uv run python -m churn.data --n 5000 --seed 42 --out data/raw/customers.csv
uv run python -m churn.prepare
uv run python -m churn.train
```

Training twice prints the same ROC AUC: the code, packages (`uv.lock`), settings
(`params.yaml`) and random seed are all fixed.

## Layout

| Path | Role |
|---|---|
| `src/churn/data.py` | generates the synthetic CRM export |
| `src/churn/config.py` | reads `params.yaml` |
| `src/churn/features.py` | features and model in one scikit-learn Pipeline |
| `src/churn/prepare.py` | removes duplicates, splits train/test |
| `src/churn/train.py` | trains and evaluates the model |
| `notebooks/` | the original notebook, kept for history |
