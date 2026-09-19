# Getting Started

This page walks you through setting up LendScope locally: Python environment, PostgreSQL reporting layer, and the notebook.

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Python | 3.13 | Used for the notebook and analysis |
| PostgreSQL | 16 | Reporting layer |
| `psql` client | any recent | **Required**: the load script uses `\copy` |
| Jupyter | any recent | Installed via `requirements.txt` |
| Disk space | a few hundred MB | Three CSVs totalling about 1.15M rows |

## 1. Clone and Install

```bash
git clone https://github.com/RajayJain/LendScope.git
cd LendScope

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## 2. Configure Environment Variables

The repo ships a `.env.example`. Copy it and fill in your own values:

```bash
cp .env.example .env
```

Never commit your `.env` file (it is already covered by `.gitignore`).

## 3. Set Up PostgreSQL

```bash
createdb lendscope
psql -U postgres -d lendscope -f sql/01_schema.sql
psql -U postgres -d lendscope -f sql/02_load_data.sql
psql -U postgres -d lendscope -f sql/03_business_questions.sql
```

| Script | Purpose |
|---|---|
| `01_schema.sql` | Creates the three tables and their indexes |
| `02_load_data.sql` | Loads the CSVs from `data/` with `\copy` |
| `03_business_questions.sql` | Runs all 32 queries (Sections A–E) |

> **Important:** `\copy` is a *psql client-side meta-command*. It works through `psql` but **not** in generic SQL runners such as DBeaver's SQL editor, pgAdmin's query tool, or most BI connectors. Run the load script from the terminal. Also run it from the repo root, or adjust the relative CSV paths.

### Verify the load

```sql
SELECT 'customers' AS tbl, COUNT(*) FROM customers
UNION ALL SELECT 'loans', COUNT(*) FROM loans
UNION ALL SELECT 'card_transactions', COUNT(*) FROM card_transactions;
```

Expected row counts:

| Table | Rows |
|---|---|
| customers | 150,000 |
| loans | 250,000 |
| card_transactions | 750,000 |

## 4. Run the Notebook

```bash
jupyter notebook notebooks/LendScope_FY2026_Analysis.ipynb
```

Run all cells top to bottom. Exported figures are written to `reports/figures/`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `syntax error at or near "\"` on load | `\copy` run outside `psql` | Use the `psql` CLI |
| `No such file or directory` on `\copy` | Wrong working directory | Run from repo root or fix paths |
| `permission denied for table` | Wrong DB role | Use `-U postgres` or grant privileges |
| Notebook can't import a package | venv not active | `source .venv/bin/activate`, reinstall |
| Very slow queries | Indexes missing | Re-run `01_schema.sql`, then `ANALYZE;` |

## Next Steps

- Explore the [Data Model](Data-Model)
- Start with the [Loan Portfolio Analytics](Loan-Portfolio-Analytics) queries
