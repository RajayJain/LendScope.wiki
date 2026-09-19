Covers **Section D** (D1–D8) of `sql/03_business_questions.sql`, built on the `card_transactions` table (750,000 rows, 638,408 of them purchases).

## Overview

| Metric | Value |
|---|---|
| Purchase volume | $69.66 M |
| Credit spend | $38.43 M (351,396 txns, avg $109.35) |
| Debit spend | $31.23 M (287,012 txns, avg $108.82) |
| Overall fraud rate | 0.439% |
| Fraud exposure | $524,528.90 |

## D1: Spend by Card Type

Filter on `transaction_type = 'PURCHASE'`.

| Card | Transactions | Total spend | Avg ticket |
|---|---|---|---|
| CREDIT | 351,396 | $38,425,728 | $109.35 |
| DEBIT | 287,012 | $31,231,838 | $108.82 |

## D2: Monthly Seasonality

Both card types rise sharply in **November and December**, mirroring holiday retail seasonality, the same pattern seen in loan originations.

## D3: Top Merchant Categories

Across 13 categories, the top five by spend are:

1. Travel
2. Electronics
3. Online Retail
4. Utilities
5. Healthcare

## D4: Fraud by Channel and Card Type

| Card | Channel | Transactions | Fraud txns | Fraud rate |
|---|---|---|---|---|
| CREDIT | ONLINE | 133,500 | 1,094 | **0.819%** |
| DEBIT | ONLINE | 109,326 | 870 | **0.796%** |
| DEBIT | MOBILE | 64,696 | 189 | 0.292% |
| DEBIT | ATM | 15,494 | 42 | 0.271% |
| CREDIT | MOBILE | 79,199 | 211 | 0.266% |
| DEBIT | POS | 147,732 | 390 | 0.264% |
| CREDIT | POS | 181,365 | 460 | 0.254% |
| CREDIT | ATM | 18,688 | 38 | 0.203% |

ONLINE (card-not-present) runs at roughly **3× the POS rate** for both card types. Card type barely matters; channel does.

## D5: Fraud by State (Top 15)

Ranks states by fraud rate. Because small states can have few transactions, consider adding a minimum-volume filter (for example `HAVING COUNT(*) >= 1000`) before acting on this list.

## D6: Credit vs Debit by Category

Behavioural split: credit skews to Travel and Electronics, debit to Grocery and Utilities.

## D7: Channel Mix and Average Ticket

| Channel | Transactions | Spend | Fraud rate |
|---|---|---|---|
| ONLINE | highest (~243 K) | highest | ~0.8% |
| POS | ~329 K | mid | ~0.26% |
| MOBILE | ~145 K | mid | ~0.28% |
| ATM | ~34 K | lowest | ~0.24% |

## D8: Top 20 Customers by Card Spend

Joins `card_transactions` to `customers` and ranks by purchase spend. Intended for VIP and cross-sell target lists.

```sql
SELECT t.customer_id, c.first_name, c.last_name, c.address_state, c.credit_score,
       COUNT(*) AS num_transactions,
       ROUND(SUM(t.amount), 2) AS total_spend
FROM card_transactions t
JOIN customers c ON c.customer_id = t.customer_id
WHERE t.transaction_type = 'PURCHASE'
GROUP BY t.customer_id, c.first_name, c.last_name, c.address_state, c.credit_score
ORDER BY total_spend DESC
LIMIT 20;
```

## Suggested Fraud Controls

| Control | Target | Why |
|---|---|---|
| 3-D Secure | ONLINE | Highest fraud rate, card-not-present |
| Device fingerprinting | ONLINE, MOBILE | Detect account takeover and bots |
| Step-up authentication | High-value ONLINE | Risk-based friction |
| Velocity rules | All channels | Catch rapid repeated attempts |

## Related Pages

- [Cross-Product Risk](Cross-Product-Risk)
- [Visual Analytics](Visual-Analytics)
