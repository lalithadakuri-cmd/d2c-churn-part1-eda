
# Data Quality Report — D2C Churn Dataset
Given 6 files: 
1. customers 
2. orders 
3. churn_labels 
4. support_tickets 
5. intervention_history 
6. web_events_snapshot 

Dataset: D2C Personal Care Brand | Snapshot Date: 2025-09-30 | Total Customers: 2400

Loaded and performed below initial checks:

## 1. Missing Values
| Dataset | Column | Missing Count | Action Taken |
|---|---|---|---|
| customers | loyalty_tier | 1386 | NaN Filled with mode |
| customers | skin_type | 401 | NaN Filled with mode |
| orders | rating | 80 | NaN Filled with median |

## 2. Duplicate Records
No duplicate rows found across all 6 datasets.

## 3. Data Type Issues
| Dataset | Column | Original Data Type | Typecasted Data Type |
|---|---|---|---|
| customers | signup_date | object | datetime64 |
| orders | order_date | object | datetime64 |
| churn_labels | snapshot_date | object | datetime64 |
| support_tickets | ticket_date | object | datetime64 |
| intervention_history | snapshot_date | object | datetime64 |
| web_events_snapshot | snapshot_date | object | datetime64 |

## 4. Invalid/Unusual Values
| Dataset | Column | Issue | Recommendation |
|---|---|---|---|
| orders | gross_amount | Max = 24789 — possibly bulk buyers (like traders/wholesalers) | Flag but retain |
| orders | discount_pct | Stored as decimal (0-1) not % | Multiply by 100 whereever reporting/calculating (Representation) |

## 5. Outliers
| Dataset | Column | Finding | Business Impact |
|---|---|---|---|
| orders | gross_amount | Few very high value orders | Possibly bulk buyers |
| orders | delivery_days | 1 order at 11 days | One-off case — acceptable |
| support_tickets | resolution_hours | Few tickets at 65-75 hrs | Churn risk! |
| support_tickets | sentiment_score | Median at -0.5 | Major churn risk! |

## 6. Join/Key Issues
All customer_ids across orders, support_tickets, web_events_snapshot, 
churn_labels and intervention_history match customers table perfectly.
Zero orphan records found.

## 7. Leakage Risk Columns
| Column | Risk | Rule |
|---|---|---|
| churn_next_60d | Direct leakage | Target variable — never use as input |
| order_date | Potential leakage | Use only records on/before snapshot date |
| ticket_date | Potential leakage | Use only records on/before snapshot date |
| snapshot_date | Potential leakage | Use only records on/before snapshot date |

## 8. Summary
- 3 columns had missing values — all treated appropriately
- 0 duplicate records across all datasets  
- 6 date columns typecasted to datetime64
- 2 representation issues flagged in orders
- All customer_ids join perfectly across datasets
- 4 leakage-risk columns identified for model building
