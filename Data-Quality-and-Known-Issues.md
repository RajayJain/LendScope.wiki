A checklist of caveats, metric-definition notes and query fixes identified while reviewing the LendScope README. Items are ordered roughly by impact.

## Summary

| # | Issue | Type | Severity |
|---|---|---|---|
| 1 | Finding #6 overstates the score / default link | Analysis | High |
| 2 | B2 "Net" gain/loss is mislabeled | Metric definition | Medium |
| 3 | E3 query can fan out rows | SQL bug | High |
| 4 | "Good loan" includes `Current` | Metric definition | Medium |
| 5 | Average interest rate described as weighted but is simple | Metric definition | Low |
| 6 | Placeholder cells in C2 / D7 tables | Documentation | Low |
| 7 | Data looks synthetic | Data provenance | Medium |
| 8 | Fraud-by-state ranks tiny states | Analysis | Low |

## 1. Finding #6 overstates the score / default link

**Problem.** The README says credit score predicts both default and fraud. The E3 table shows loan charge-off is essentially flat (12.26%–12.47%) across score bands. Only fraud declines (0.723% to 0.382%).

**Fix.** Reword to "credit score is a fraud signal; it does not separate defaults in this dataset." Update Recommended Action #4 accordingly. See [Key Findings and Actions](Key-Findings-and-Actions).

## 2. B2 "Net gain/loss" is mislabeled

**Problem.** The "Net" column repeats amount received (+$516.56 M good, +$20.83 M bad).

**Fix.** Net position is received minus funded:

```sql
SELECT
  CASE WHEN loan_status IN ('Fully Paid','Current') THEN 'Good Loan' ELSE 'Bad Loan' END AS bucket,
  ROUND(SUM(funded_amount)/1e6, 2)                   AS funded_m,
  ROUND(SUM(total_payment)/1e6, 2)                   AS received_m,
  ROUND((SUM(total_payment) - SUM(funded_amount))/1e6, 2) AS net_position_m
FROM loans
GROUP BY 1;
```

From the README figures this gives roughly −$1,801 M (good) and −$309 M (bad). The good-loan figure is large and negative mainly because most loans are still `Current` with payments outstanding.

## 3. E3 query can fan out rows

**Problem.** `bands` is LEFT JOINed to both `loans` and `card_transactions` on `customer_id`. A customer with 2 loans and 50 transactions yields 100 rows, so the charge-off rate is weighted by transaction count and the fraud rate by loan count.

**Fix.** Pre-aggregate each table by customer, then join. A corrected query is on [Cross-Product Risk](Cross-Product-Risk#query-caution). Re-check the same pattern in any other query that joins two one-to-many tables to `customers`.

## 4. "Good loan" includes `Current`

**Problem.** Current loans haven't had time to default, so 87.6% "good" is optimistic for a young book.

**Suggestions.**
- Add a **vintage view** (charge-off by `issue_date` month or quarter).
- Report a **matured-only** rate (e.g. loans older than 12 months).
- Show `Fully Paid`, `Current` and `Charged Off` separately alongside the bucketed view.

## 5. Average interest rate is not weighted

**Problem.** A4 says "weighted across all grades" but uses `AVG(int_rate)`.

**Fix.** Either drop the word "weighted", or compute:

```sql
SELECT ROUND(100 * SUM(int_rate * funded_amount) / SUM(funded_amount), 2) AS weighted_avg_int_rate_pct
FROM loans;
```

## 6. Placeholder cells

Several README tables (C2 state rows, C3 term counts, D7 spend and ticket) show "—", "highest" or "~". Replace with query output so documentation is reproducible.

## 7. Data appears synthetic

Signals: flat charge-off by credit-score band, very regular grade-to-grade patterns, and uniformly clean distributions. If the data is generated, say so explicitly in the README, and treat business conclusions as illustrative. The current license note says the data is "anonymised and aggregated", which reads differently from "synthetic".

## 8. Fraud-by-state ranking

D5 orders by fraud rate with no volume floor, so low-volume states can top the list by chance. Add `HAVING COUNT(*) >= <threshold>` or show confidence intervals.

## Validation Checklist

Run these after any data reload:

```sql
-- Row counts
SELECT COUNT(*) FROM customers;          -- 150,000
SELECT COUNT(*) FROM loans;              -- 250,000
SELECT COUNT(*) FROM card_transactions;  -- 750,000

-- Orphans (should be 0)
SELECT COUNT(*) FROM loans l
LEFT JOIN customers c USING (customer_id) WHERE c.customer_id IS NULL;

SELECT COUNT(*) FROM card_transactions t
LEFT JOIN customers c USING (customer_id) WHERE c.customer_id IS NULL;

-- Status values
SELECT loan_status, COUNT(*) FROM loans GROUP BY 1;

-- Good + bad should equal total
SELECT COUNT(*) FROM loans;              -- 250,000 = 218,996 + 31,004
```

## Related Pages

- [Data Model](Data-Model)
- [Roadmap and Contributing](Roadmap-and-Contributing)
