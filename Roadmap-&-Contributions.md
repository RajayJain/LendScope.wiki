## Status

| Item | Status |
|---|---|
| PostgreSQL schema and indexes | Done |
| SQL business-question layer (32 queries) | Done |
| Visual analytics notebook | Done |
| Cross-product risk analysis | Done |
| Streamlit executive dashboard | Planned |
| dbt models for warehouse | Planned |
| ML default-prediction model (XGBoost) | Planned |
| Airflow DAG for monthly refresh | Planned |

## Proposed Priorities

| Priority | Item | Why |
|---|---|---|
| 1 | Fix documentation and query issues | See [Data Quality and Known Issues](Data-Quality-and-Known-Issues); improves credibility |
| 2 | Vintage / cohort analysis | Makes charge-off rates meaningful for a young book |
| 3 | Streamlit dashboard | Puts KPIs and drill-downs in front of stakeholders |
| 4 | dbt models | Version-controlled, tested transformations |
| 5 | XGBoost default model | Needs matured loans and features beyond score; see below |
| 6 | Airflow refresh | Automates monthly reporting |

### Notes on the ML model

- Use **grade, tenure, DTI, income, purpose, home ownership** as candidate features; customer credit score alone did not separate defaults in this dataset.
- Define the target on **matured** loans, or model time-to-default, to avoid labelling `Current` loans as "good".
- Split by `issue_date` (time-based), not randomly, to avoid leakage.
- Track AUC, KS and calibration by grade.

### Notes on a fraud model

- Channel, amount, category, international flag and time-of-day are natural features.
- Fraud is rare (~0.44%). Use PR-AUC, and cost-weighted thresholds using fraud exposure.

## Conventions

### SQL

- One query per business question, labelled with its ID (e.g. `-- E3`).
- Explicit column aliases, dashboard-ready names (`*_pct`, `*_amount`).
- Use CTEs to pre-aggregate before joining one-to-many tables.
- Use `NULLIF` on denominators.
- Keep percentages rounded consistently (2 dp for loans, 3 dp for fraud).

### Python

- One notebook section per business theme.
- Aggregate before plotting.
- Save figures to `reports/figures/` with snake_case names.
- Pin dependency versions in `requirements.txt`.

### Git

| Item | Convention |
|---|---|
| Branches | `feature/<short-name>`, `fix/<short-name>` |
| Commits | Imperative, e.g. "Fix E3 row fan-out" |
| Secrets | Never commit `.env`; update `.env.example` instead |
| Large data | Keep CSVs out of history if they grow; consider Git LFS |

## How to Contribute

1. Fork the repository and create a branch.
2. Make your change; re-run affected SQL and notebook cells.
3. Update the relevant wiki page and the README if numbers change.
4. Open a pull request describing *what changed* and *which numbers moved*.

### Pull request checklist

- [ ] Queries run cleanly from `psql` on a fresh database
- [ ] Notebook runs top to bottom
- [ ] README and wiki figures match query output
- [ ] No credentials or personal data committed
- [ ] New metrics are defined on the [Data Model](Data-Model) page

## License

MIT. Contributions are accepted under the same license.
