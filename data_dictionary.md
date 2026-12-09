# Synthetic Banking Capstone — Data Dictionary

All records are deterministic synthetic examples created by `scripts/generate_dataset.py` with seed `20221225`. No real bank/customer/card/loan records are used. This is a regional banking learning scenario, not Mashreq data or an endorsement.

## Package and scale

- Four calendar years: 2022, 2023, 2024, and 2025.
- Sixteen transaction source extracts: four quarter files per year. Each yearly folder is named `year=YYYY` and contains Q1–Q4.
- Source formats include CSV, JSON Lines (`.jsonl`), and Parquet. Per-quarter pattern: Q1 CSV, Q2 JSONL, Q3 Parquet, Q4 CSV.
- Seventeen additional entity/reference files bring the source package to thirty-three files.
- `consolidated/transactions_2022_2025_consolidated_raw.csv` is a single CSV containing the raw four-year transaction event rows, including injected defects. Its byte size is recorded in `generation_summary.json` and `manifest.csv`.
- `manifest.csv` gives source path, format, bytes, row count, and SHA-256 digest. `generation_summary.json` records transaction source rows and injected duplicate/conflicting-key rows.

## Transaction extract

**Path:** `source/transactions/year=YYYY/transactions_YYYY_QN.*`  
**Grain:** one transaction event before cleaning. Event types include purchases, cash withdrawals, refunds, transfers, fees, and reversals. All identifiers are synthetic.

| Field | Meaning |
|---|---|
| `transaction_id` | Synthetic transaction business key. Conflicting rows reuse this key. |
| `event_id` | Synthetic event identifier; conflicting rows use a `CONFLICT` prefix. |
| `customer_id`, `account_id`, `card_id` | Synthetic customer/account/card keys linked to corresponding masters. |
| `transaction_timestamp`, `posting_date` | Event timestamp with `+04:00` offset and posting date. Invalid dates are intentional. |
| `amount`, `currency` | Decimal amount represented as text and currency code. Unsupported `XXX` values are intentional. |
| `merchant_id`, `merchant_category` | Synthetic merchant key and category/MCC-style code. |
| `transaction_type`, `transaction_status` | Event type and authorization/posting status. |
| `channel`, `entry_mode` | POS, e-commerce, ATM, mobile, branch, contactless and card-entry mode labels. |
| `country_code`, `city`, `branch_id` | Synthetic regional location and branch reference. |
| `is_international`, `is_reversal` | Stringified boolean values. |
| `original_transaction_id` | Original event key for some refund/reversal examples. |
| `device_id`, `authorization_code` | Synthetic technical identifiers, not payment credentials. |
| `loan_id` | Optional synthetic loan relationship. |
| `source_system` | Synthetic source label (card authorization, core banking, mobile app, ATM switch). |
| `ingestion_year`, `ingestion_quarter` | Year and quarter labels. |

All transaction columns are string-typed in source files so that CSV, JSONL, and Parquet can be conformed using one explicit schema. Cast dates and amounts in Silver.

## Other source entities

| Relative path | Grain/key | Important fields / purpose |
|---|---|---|
| `customers/customers_master.csv` | Customer; key `customer_id` (plus two exact duplicates) | Customer type, segment, nationality/residency, city, risk band, onboarding date, preferred language, synthetic `.invalid` email, active flag. |
| `accounts/accounts_2025.jsonl` | Account; key `account_id` | Customer, account type, currency, open date, status, branch, available balance. |
| `cards/cards_master.parquet` | Card; key `card_id` | Account, credit/debit/prepaid type, network, issue/expiry, status, optional credit limit. No PAN or CVV. |
| `merchants/merchant_directory.jsonl` | Merchant; key `merchant_id` (plus one duplicate) | Invented merchant name, category, country, city, e-commerce flag. |
| `reference/branches.csv` | Branch; key `branch_id` | Branch name, city, country, region, opened year, digital hub flag. Dataflow Gen2 example. |
| `reference/products.parquet` | Product; key `product_id` | Product name/family, currency, active flag, effective date. |
| `reference/channels.csv` | Channel; key `channel_id` | Channel name/group and digital flag. |
| `reference/fx_rates.jsonl` | Month/from-currency | Synthetic illustrative rate to AED; not a real rate source. |
| `reference/staff.csv` | Staff member; key `staff_id` | Branch, role, start date, active flag. |
| `reference/product_rates.parquet` | Product/effective month | Synthetic annual rate and fixed/variable flag; not a real offer. |
| `loans/loan_applications.csv` | Loan application; key `loan_id` (plus one duplicate) | Customer, product, application date, decision, approved amount, currency, tenor. |
| `loans/loan_disbursements.jsonl` | Disbursement event; key `disbursement_id` | Loan, date, amount, currency, settlement status. |
| `loans/loan_repayments.parquet` | Repayment event; key `repayment_id` (plus one duplicate) | Loan, payment date, principal/interest, channel, status. |
| `loans/month_end_snapshots.csv` | Loan/month-end snapshot | 3,750 loans across all 48 months; loan, month, outstanding balance, days past due, status, currency. Intended key is loan plus month. |
| `servicing/card_disputes.jsonl` | Dispute; key `dispute_id` (plus one duplicate) | Transaction link, date, reason, status, disputed amount, currency. |
| `servicing/service_cases.csv` | Service case; key `case_id` | Customer, date, case type, priority, resolution hours, optional satisfaction score. Null scores are not zero. |
| `risk/fraud_alerts.jsonl` | Alert; key `alert_id` | Transaction link, timestamp, alert type, score, disposition. Synthetic training examples only. |

## Intentional transaction defects

| Defect | Generator rule | Suggested treatment |
|---|---|---|
| Optional nulls | Every 137th event has one of customer, card, merchant, city, or channel nulled. | Quarantine missing required customer IDs; set missing optional labels to `UNKNOWN`. |
| Unsupported currency | Every 9,973rd event has currency `XXX`. | Quarantine or use a controlled unknown code; never count it as AED. |
| Invalid date | Every 19,991st event has an invalid posting date. | Quarantine with `invalid_posting_date`. |
| Exact duplicate | Every 1,009th event is emitted again exactly. | Remove repeated rows and compare counts. |
| Conflicting duplicate key | Every 4,001st event has a second row with the same transaction key and a changed amount/event ID. | Apply a deterministic conflict rule and preserve rejected rows for review. |

Other entities include their own exact duplicate or null examples. All balances, rates, risk scores, labels, and values are fictional and for analytics education only.
