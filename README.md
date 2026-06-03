
# Part 1 — Data Audit & EDA | D2C Churn Analysis
## About This Project
D2C Customer Churn Intelligence & Retention API: A D2C personal-care brand wants to reduce customer churn without blindly giving discounts to every customer - accordingly come with the Retention strategy.

## Project Files
| File | Description |
|---|---|
| `eda_audit.ipynb` | Auditing the raw data, perform exploratory analysis, and convert the observations into business hypotheses |
| `data_quality_report.md` | Summarizes the data-quality issues found and how they may affect analysis or modeling |
| `business_memo.md` | Concise business-facing memo |

## Input Data Files
| File | Description |
|---|---|
| `customers.csv` | Static customer profile and acquisition attributes |
| `orders.csv` | Full order-level transaction history (pre- and post-snapshot) |
| `churn_labels.csv` | Target variable and train/val/test split assignment |
| `support_tickets.csv` | Customer-service interactions |
| `intervention_history.csv` | Most recent campaign/intervention per customer |
| `web_events_snapshot.csv` | 30-day web/app activity of customers as of snapshot date |

## How to Run
1. Open `eda_audit.ipynb` in Google Colab
2. Mount your Google Drive when prompted
3. Ensure the dataset folder `d2c churn data package` is added 
   as a shortcut in your Google Drive under `Capstone Project/`
4. Run all cells sequentially (Runtime → Run All)
5. All outputs, charts and findings will be generated automatically
6. Refer to `data_quality_report.md` for data quality findings
7. Refer to `business_memo.md` for business insights and recommendations

## Requirements
See `requirements.txt` for all dependencies.
