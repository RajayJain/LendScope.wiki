# Data Model

LendScope uses three tables. `customers` is the hub; `loans` and `card_transactions` both reference it.

```mermaid
erDiagram
    CUSTOMERS ||--o{ LOANS : "applies for"
    CUSTOMERS ||--o{ CARD_TRANSACTIONS : "makes"
```

| Table | Rows | Columns | Primary key | Foreign key |
|---|---|---|---|---|
| `customers` | 150,000 | 13 | `customer_id` | none |
| `loans` | 250,000 | 27 | `loan_id` | `customer_id` |
| `card_transactions` | 750,000 | 14 | `transaction_id` | `customer_id` |

## `customers`

| Column | Type | Description |
|---|---|---|
| `customer_id` | varchar (PK) | Unique customer identifier |
| `first_name`, `last_name` | varchar | Name |
| `gender` | char | Gender code |
| `date_of_birth` | date | Date of birth |
| `address_state` | char | US state of residence |
| `city` | varchar | City |
| `employment_title` | varchar | Job title |
| `employment_length` | varchar | Tenure bucket (e.g. `< 1 year`, `10+ years`) |
| `home_ownership` | varchar | `MORTGAGE`, `RENT`, `OWN`, `OTHER` |
| `annual_income` | numeric | Annual income |
| `credit_score` | smallint | Customer credit score |
| `signup_date` | date | Relationship start date |

## `loans`

| Group | Columns |
|---|---|
| Identity | `loan_id` (PK), `customer_id` (FK) |
| Borrower profile | `address_state`, `emp_length`, `emp_title`, `home_ownership`, `annual_income`, `total_acc`, `verification_status`, `application_type` |
| Product | `purpose`, `term_months` (36 or 60), `grade`, `sub_grade` |
| Pricing and size | `int_rate`, `installment`, `loan_amount`, `funded_amount`, `dti` |
| Performance | `loan_status`, `total_payment`, `total_rec_prncp`, `total_rec_int` |
| Dates | `issue_date`, `last_payment_date`, `next_payment_date`, `last_credit_pull_date` |

### Key `loans` fields

| Field | Notes |
|---|---|
| `grade` | A (best) to G (worst) |
| `loan_status` | `Fully Paid`, `Current`, `Charged Off` |
| `int_rate`, `dti` | Stored as fractions, so the SQL multiplies by 100 for display |
| `total_payment` | Used as "amount received" in the KPIs |
| `term_months` | 36 (~70% of loans) or 60 (~30%) |

## `card_transactions`

| Column | Type | Description |
|---|---|---|
| `transaction_id` | varchar (PK) | Unique ID |
| `customer_id` | varchar (FK) | Owning customer |
| `card_type` | varchar | `CREDIT` or `DEBIT` |
| `card_last4` | smallint | Last four digits |
| `transaction_date`, `transaction_time` | date, time | Timestamp parts |
| `merchant_category` | varchar | 13 categories (Travel, Electronics, Online Retail, ...) |
| `transaction_type` | varchar | `PURCHASE` and other types |
| `channel` | varchar | `ATM`, `MOBILE`, `ONLINE`, `POS` |
| `amount` | numeric | Transaction amount |
| `state`, `city` | char, varchar | Transaction location |
| `is_international` | smallint | 0/1 flag |
| `is_fraud` | smallint | 0/1 flag |

> Of 750,000 transactions, 638,408 have `transaction_type = 'PURCHASE'`. Spend metrics filter on this; fraud metrics use all rows.

## Business Definitions

| Term | Definition |
|---|---|
| **Good loan** | `loan_status IN ('Fully Paid', 'Current')` |
| **Bad loan** | `loan_status = 'Charged Off'` |
| **Charge-off rate** | Charged-off loans / total loans in the segment |
| **Amount received** | `SUM(total_payment)` |
| **MTD** | Calendar month of the latest `issue_date` in the data |
| **Fraud rate** | `SUM(is_fraud) / COUNT(*)` over card transactions |
| **Fraud exposure** | `SUM(amount)` where `is_fraud = 1` |
| **Total relationship value** | Loan funded amount + card purchase spend (per customer) |

See [Data Quality and Known Issues](Data-Quality-and-Known-Issues) for caveats on these definitions.
