| # | Finding | Evidence | Confidence |
|---|---|---|---|
| 1 | Underwriting grade is well calibrated | Charge-off rises 3.07% (A) to 40.30% (G); interest rate rises with it | High |
| 2 | Regional concentration | CA, TX, NY lead funded volume | Medium (share not quantified in README) |
| 3 | Tenure and home ownership differentiate risk | 10+ years lowest charge-off, < 1 year highest | Medium |
| 4 | Q4 seasonality in loans and cards | Nov–Dec peak in both books | High |
| 5 | Fraud concentrates in ONLINE | ~0.8% vs ~0.26% POS (about 3×) | High |
| 6 | Credit score is a fraud signal | Fraud falls ~47% Poor to Exceptional | High for fraud; **not supported for default** |

> **Correction to the original finding #6:** the score-band table shows flat loan charge-off (12.26%–12.47%). Credit score predicts *fraud* in this data, not *default*. See [Cross-Product Risk](Cross-Product-Risk).

## Recommended Actions

| # | Action | Rationale | Owner |
|---|---|---|---|
| 1 | Tighten underwriting on grades E–G, sub-1-year tenure and renters | E–G charge off at 24–40%; the rate premium only partly covers loss | Risk |
| 2 | Diversify origination outside CA / TX / NY | Concentration amplifies regional shocks | Strategy |
| 3 | Add 3-D Secure, device fingerprinting and step-up auth for ONLINE | ONLINE fraud is ~3× POS | Fraud Ops |
| 4 | Build a unified risk view: loan grade and tenure for credit risk, credit score and channel for fraud | The two risks are driven by different signals here | Data Science |
| 5 | Pre-position Q4 capacity (underwriting and fraud ops) | Both books peak Nov–Dec | Operations |

## Sizing the Opportunity (illustrative)

Using figures from the README:

| Lever | Base figure | Note |
|---|---|---|
| Grade E–G loans | 39,958 loans (25,024 + 9,959 + 4,975), ~16% of the book | Highest-loss segment |
| Bad-loan funded amount | $330.19 M | Only $20.83 M recovered |
| Online fraud | 1,964 fraud txns of 3,294 total | About 60% of fraud events |

These are directional. Validate against the data before using in a business case.

## Caveats

- The loan book is young, so "good loan" share will likely fall as loans mature.
- The data appears synthetic (see [Data Quality and Known Issues](Data-Quality-and-Known-Issues)). Treat findings as a methodology demonstration unless validated on real data.

## Related Pages

- [Loan Portfolio Analytics](Loan-Portfolio-Analytics)
- [Card Analytics](Card-Analytics)
- [Roadmap and Contributing](Roadmap-and-Contributing)
