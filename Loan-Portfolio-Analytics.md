Covers **Sections A, B and C** of `sql/03_business_questions.sql`.

## Section A: Core Loan KPIs

| ID | Question | Result |
|---|---|---|
| A1 | Total applications / MTD | 250,000 / 24,929 |
| A2 | Total funded / MTD funded | $2,647,905,650 / $264,799,500 |
| A3 | Total received / MTD received | $537,388,700 / $19,179,081 |
| A4 | Average interest rate | 11.95% |
| A5 | Average DTI | 19.04% |
| A6 | One-shot KPI scorecard | Combines the above in one query |

**Reading the numbers**

- Received / funded is only **20.3%**. FY2026 is a young vintage, and most loans are still `Current`.
- Average DTI of 19.04% sits well under the common 36% retail-lending ceiling.

```sql
-- A6: one-shot scorecard
SELECT
    COUNT(*)                        AS total_applications,
    ROUND(SUM(funded_amount),2)     AS total_funded_amount,
    ROUND(SUM(total_payment),2)     AS total_amount_received,
    ROUND(AVG(int_rate)*100,2)      AS avg_interest_rate_pct,
    ROUND(AVG(dti)*100,2)           AS avg_dti_pct
FROM loans;
```

## Section B: Good Loan vs Bad Loan

### B1: Application share

| Bucket | Applications | Share |
|---|---|---|
| Good (Fully Paid + Current) | 218,996 | 87.60% |
| Bad (Charged Off) | 31,004 | 12.40% |

### B2: Funded vs received by bucket

| Bucket | Funded | Received |
|---|---|---|
| Good | $2,317.71 M | $516.56 M |
| Bad | $330.19 M | $20.83 M |

> The README labels received amounts as "Net". True net is *received minus funded*. See [Data Quality and Known Issues](Data-Quality-and-Known-Issues#2-b2-net-gainloss-is-mislabeled).

### B3: Charge-off rate by credit grade

| Grade | Loans | Charge-off rate | Avg interest rate |
|---|---|---|---|
| A | 39,809 | 3.07% | 6.30% |
| B | 60,088 | 6.10% | 8.60% |
| C | 64,937 | 11.07% | 11.50% |
| D | 45,208 | 17.08% | 14.81% |
| E | 25,024 | 23.92% | 18.20% |
| F | 9,959 | 32.30% | 21.90% |
| G | 4,975 | 40.30% | 25.92% |

Charge-off climbs monotonically from A to G, and interest rate rises alongside it, so pricing tracks risk.

## Section C: Segment and Trend Views

| ID | Analysis | Group by | Key takeaway |
|---|---|---|---|
| C1 | Monthly trend | `date_trunc('month', issue_date)` | Applications, funded and received rise into Q4, peaking Nov–Dec |
| C2 | Top 15 states | `address_state` | CA, TX, NY lead funded volume (~12% charge-off each) |
| C3 | Loan term | `term_months` | ~70% 36-month, ~30% 60-month |
| C4 | Employment length | `emp_length` | 10+ years lowest charge-off; < 1 year highest |
| C5 | Loan purpose | `purpose` | Debt consolidation, credit card, home improvement lead |
| C6 | Home ownership | `home_ownership` | MORTGAGE, RENT, OWN, OTHER |

### Query pattern

Most Section C queries share one shape: a dimension, a count, funded total, and charge-off rate.

```sql
SELECT
    <dimension>,
    COUNT(*)                                   AS applications,
    ROUND(SUM(funded_amount), 2)               AS total_funded_amount,
    ROUND(100.0 * SUM(CASE WHEN loan_status='Charged Off'
                           THEN 1 ELSE 0 END) / COUNT(*), 2) AS charge_off_rate_pct
FROM loans
GROUP BY <dimension>;
```

### Loan purposes (ranked by funded amount, top three)

1. `debt_consolidation`
2. `credit_card`
3. `home_improvement`

Followed by `major_purchase`, `small_business`, `medical`, `car`, `moving`, `other`, `vacation`, `house`, `renewable_energy`.

## Related Pages

- [Visual Analytics](Visual-Analytics) for the matching charts
- [Key Findings and Actions](Key-Findings-and-Actions)
