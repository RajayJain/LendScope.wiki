The notebook `notebooks/LendScope_FY2026_Analysis.ipynb` is the storytelling layer of LendScope. It uses **pandas** for wrangling, **Plotly** for interactive charts, and **matplotlib / seaborn** for static exports.

## Themes

| Theme | What it shows |
|---|---|
| Time-series trends | Monthly origination, funded vs received, card-spend seasonality |
| Regional and segment views | State-level funded volume, employment tenure risk, home-ownership mix |
| Interactive dashboards | Hover drill-downs across grades, purposes, merchant categories |
| Cross-product risk | How credit score relates to default and to fraud |
| Customer value | 360° relationship views for VIP identification |

## Chart Catalogue

| # | Chart | Type | Library | Exported file |
|---|---|---|---|---|
| 1 | Good vs bad loans (share and amounts) | Pie + grouped bar | matplotlib | `good_vs_bad_loans.png` |
| 2 | Charge-off rate by credit grade | Bar, colour = avg rate | Plotly | `charge_off_by_grade.png` |
| 3 | Monthly funded vs received | Dual line | Plotly | `monthly_trend.png` |
| 4 | Monthly applications trend | Area | Plotly | none |
| 5 | Top 15 states by funded amount | Bar, colour = charge-off | Plotly | `top_states_funded.png` |
| 6 | Loan term distribution | Donut | Plotly | `loan_term_distribution.png` |
| 7 | Applications by employment length | Bar, colour = charge-off | Plotly | `employment_length.png` |
| 8 | Funded amount by loan purpose | Ranked bar | Plotly | `loan_purpose.png` |
| 9 | Home ownership breakdown | Treemap | Plotly | `home_ownership_treemap.png` |
| 10 | Credit vs debit spend | Donut | Plotly | `card_spend_by_type.png` |
| 11 | Monthly card spend by type | Multi-line | Plotly | `monthly_card_spend.png` |
| 12 | Merchant category spend | Ranked bar | Plotly | `merchant_categories.png` |
| 13 | Fraud rate by channel and card | Grouped bar | Plotly | `fraud_by_channel.png` |
| 14 | Credit score band vs risk | Dual-axis bar | matplotlib | `score_band_risk.png` |

All exports live in `reports/figures/`.

## Suggested Notebook Structure

1. **Setup**: imports, theme, data loading (CSV or `psycopg`/SQLAlchemy from PostgreSQL)
2. **Data checks**: row counts, nulls, dtypes, date ranges
3. **Loan KPIs**: scorecard and good/bad split
4. **Risk by segment**: grade, tenure, purpose, home ownership, state
5. **Trends**: monthly loans and card spend
6. **Card and fraud**: channel, category, state
7. **Cross-product**: score bands, Customer 360
8. **Export**: save figures to `reports/figures/`

## Style Guide

| Element | Convention |
|---|---|
| Risk colour scale | Green (low) to red (high) |
| Credit / debit | Blue = credit, amber = debit |
| Titles | State the insight, not just the metric |
| Axis units | Always label $ vs % vs count |
| Exports | PNG, at least 1200 px wide |

## Tips

- **Static exports from Plotly** need the `kaleido` package (`fig.write_image(...)`).
- **Large tables**: aggregate in SQL or pandas *before* plotting. Don't send 750K rows to Plotly.
- **Keep SQL and notebook numbers in sync.** If a query changes, re-run the corresponding chart. See [Data Quality and Known Issues](Data-Quality-and-Known-Issues).

## Related Pages

- [Loan Portfolio Analytics](Loan-Portfolio-Analytics)
- [Card Analytics](Card-Analytics)
- [Cross-Product Risk](Cross-Product-Risk)
