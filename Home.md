# LendScope Wiki

**LendScope** is a FY2026 analytics project for a mid-sized retail bank. It combines a **loan book** (250,000 applications) with a **card transaction book** (750,000 transactions) and answers **32 business questions** across two tracks:

| Track | Deliverable | Purpose |
|---|---|---|
| Visual analytics (Python) | `notebooks/LendScope_FY2026_Analysis.ipynb` | Trend storytelling, interactive charts, cross-product risk narratives |
| Reporting layer (PostgreSQL) | `sql/03_business_questions.sql` | BI-ready queries for dashboards and scheduled reports |

## Wiki Contents

| Page | What you'll find |
|---|---|
| [Getting Started](Getting-Started) | Install, database setup, running the notebook |
| [Data Model](Data-Model) | Tables, columns, relationships, business definitions |
| [Loan Portfolio Analytics](Loan-Portfolio-Analytics) | Sections A–C: KPIs, good vs bad loans, segment views |
| [Card Analytics](Card-Analytics) | Section D: spend, seasonality, fraud, VIP customers |
| [Cross-Product Risk](Cross-Product-Risk) | Section E: fraud vs default, Customer 360, score bands |
| [Visual Analytics](Visual-Analytics) | Notebook structure and chart catalogue |
| [Key Findings and Actions](Key-Findings-and-Actions) | Headline insights and recommended actions |
| [Data Quality and Known Issues](Data-Quality-and-Known-Issues) | Caveats, query fixes, metric-definition notes |
| [Roadmap and Contributing](Roadmap-and-Contributing) | Planned work, conventions, how to contribute |

## Headline Numbers (FY2026)

**Loan book**

| KPI | Value |
|---|---|
| Total applications | 250,000 |
| Total funded | $2,647.91 M |
| Amount received | $537.39 M |
| Average interest rate | 11.95% |
| Average DTI | 19.04% |
| Good loans | 87.60% |
| Charged off | 12.40% |

**Card book**

| KPI | Value |
|---|---|
| Purchase volume | $69.66 M |
| Purchase transactions | 638,408 |
| Fraud rate | 0.439% |
| Fraud exposure | $524,529 |
| Credit card spend | $38.43 M |
| Debit card spend | $31.23 M |
| Average ticket | ~$109 |
| Top fraud channel | ONLINE |

## Tech Stack

Python 3.13 · pandas · numpy · matplotlib · seaborn · plotly · PostgreSQL 16 · Jupyter

## Repository Layout

```
lendscope/
├── data/          customers.csv · loans.csv · card_transactions.csv
├── sql/           01_schema.sql · 02_load_data.sql · 03_business_questions.sql
├── notebooks/     LendScope_FY2026_Analysis.ipynb
├── reports/       figures/ (exported chart PNGs)
├── requirements.txt
└── README.md
```

## License

MIT. See the `LICENSE` file in the repository.
