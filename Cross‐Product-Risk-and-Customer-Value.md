Covers **Section E** (E1–E3), which joins the loan and card books through `customers`.

## E1: Do charge-off customers show higher card fraud?

| Customer has a charge-off? | Fraud rate |
|---|---|
| No | 0.429% |
| Yes | 0.433% |

The relative difference is about 1%. **Loan default status is not a strong predictor of card fraud.**

## E2: Customer 360, Top Relationship Value

Combines each customer's total loan funded amount with total card purchase spend. Use `LEFT JOIN` on pre-aggregated subqueries so customers with only one product are kept.

| # | Customer | State | Score | Loan funded | Card spend | Total |
|---|---|---|---|---|---|---|
| 1 | Aisha White | FL | 707 | $274,100 | $148.83 | $274,248.83 |
| 2 | Liam Thompson | CA | 793 | $270,850 | $224.56 | $271,074.56 |
| 3 | Priya Gonzalez | IL | 758 | $255,700 | $645.36 | $256,345.36 |
| 4 | Mia Scott | MA | 724 | $240,000 | $503.18 | $240,503.18 |
| 5 | James Lopez | WV | 762 | $228,700 | $409.63 | $229,109.63 |

Because loan amounts are orders of magnitude larger than card spend, "relationship value" is dominated by lending. Consider a weighted score or separate loan and card rankings.

## E3: Credit Score Band vs Loan and Fraud Risk

| Score band | Loan charge-off | Card fraud |
|---|---|---|
| Poor (<580) | 12.26% | 0.723% |
| Fair (580–669) | 12.32% | 0.503% |
| Good (670–739) | 12.45% | 0.400% |
| Very Good (740–799) | 12.47% | 0.392% |
| Exceptional (800+) | 12.26% | 0.382% |

### What this actually shows

- **Card fraud falls about 47%** from Poor to Exceptional, a real gradient.
- **Loan charge-off is flat** (12.26%–12.47%) across all bands. In this data, customer credit score does *not* separate defaulters from non-defaulters.

The original README states that credit score predicts *both* default and fraud. The table supports that for fraud only. See [Data Quality and Known Issues](Data-Quality-and-Known-Issues#1-finding-6-overstates-the-score--default-link).

### Query caution

The published E3 query joins `loans` and `card_transactions` to the same customer set directly. That multiplies rows (each loan is repeated once per transaction), so both rates are distorted. Pre-aggregate each table first:

```sql
WITH bands AS (
    SELECT customer_id,
        CASE
            WHEN credit_score < 580 THEN '1. Poor (<580)'
            WHEN credit_score < 670 THEN '2. Fair (580-669)'
            WHEN credit_score < 740 THEN '3. Good (670-739)'
            WHEN credit_score < 800 THEN '4. Very Good (740-799)'
            ELSE '5. Exceptional (800+)'
        END AS score_band
    FROM customers
),
loan_agg AS (
    SELECT customer_id,
           COUNT(*) AS n_loans,
           SUM(CASE WHEN loan_status = 'Charged Off' THEN 1 ELSE 0 END) AS n_charged_off
    FROM loans GROUP BY customer_id
),
txn_agg AS (
    SELECT customer_id,
           COUNT(*) AS n_txn,
           SUM(is_fraud) AS n_fraud
    FROM card_transactions GROUP BY customer_id
)
SELECT
    b.score_band,
    ROUND(100.0 * SUM(la.n_charged_off) / NULLIF(SUM(la.n_loans), 0), 2) AS loan_charge_off_rate_pct,
    ROUND(100.0 * SUM(ta.n_fraud)       / NULLIF(SUM(ta.n_txn), 0), 3)   AS card_fraud_rate_pct
FROM bands b
LEFT JOIN loan_agg la ON la.customer_id = b.customer_id
LEFT JOIN txn_agg  ta ON ta.customer_id = b.customer_id
GROUP BY b.score_band
ORDER BY b.score_band;
```

Re-run and compare with the table above. The exact figures may shift.

## Implications for a Unified Risk Score

| Signal | Predicts fraud? | Predicts default? |
|---|---|---|
| Customer credit score | Yes (strong gradient) | Not in this data |
| Loan grade (A–G) | Not tested | Yes (3% to 40%) |
| Employment tenure | Not tested | Yes |
| Prior charge-off | No (E1) | n/a |

A unified score should combine **loan grade and tenure for credit risk** with **credit score and channel for fraud risk**, rather than assuming one score serves both.
