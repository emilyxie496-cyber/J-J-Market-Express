# Setup

This repository contains Jupyter notebooks for data exploration, dashboard analysis, failure prediction, and customer complaint analysis. The source data is bundled in `jj_market_express.duckdb`.

## Prerequisites

- Python 3.10 or newer
- JupyterLab or Jupyter Notebook
- Git

## Create a local environment

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyterlab duckdb pandas numpy plotly scikit-learn ipython
```

The customer-review notebook also uses PyTorch and Hugging Face Transformers:

```bash
python -m pip install torch transformers
```

Installing the additional NLP packages is optional if you only plan to run the other notebooks.

## Open the notebooks

Start JupyterLab:

```bash
jupyter lab
```

Open each notebook and select the `.venv` kernel.

- `p1_Explore _the_Data.ipynb` - inspect the database and prepare the analysis.
- `p2_dashboard.ipynb` - review the shift-lead dashboard and visualizations.
- `p3_Predicting_Failures.ipynb` - train and evaluate the failure prediction model.
- `P4_Listen_To_Customers.ipynb` - analyze customer reviews and complaint sentiment.

## Run from the repository root

Keep the repository root as your working directory. The notebooks reference `jj_market_express.duckdb` directly; opening or running a notebook from another directory may prevent it from finding the database.

To validate the setup, open `p1_Explore _the_Data.ipynb`, run all cells, and confirm that the database tables are visible and plots render.

## Working with the database

You can open the bundled DuckDB database with:

```bash
python - <<'PY'
import duckdb

con = duckdb.connect("jj_market_express.duckdb", read_only=True)
print(con.execute("SHOW TABLES").fetchall())
con.close()
PY
```

Use read-only mode for normal analysis. Avoid replacing or overwriting the database unless the change is an intentional part of the work.
