# 📊 Corporate Expense Audit & Financial Anomaly Detection Pipeline

An end-to-end financial data auditing and anomaly detection pipeline built using **Python, Pandas, NumPy, and Seaborn**, combining **ACCA accounting controls** with statistical risk analysis (`Z-Score`).

## 🎯 Business Problem Solved
Finance teams process thousands of monthly vendor invoices where duplicate billing, negative/corrupt entries, unapproved expenses, and high-value fraudulent spikes often go undetected. This automated pipeline cleans raw accounting ledgers, enforces internal approval controls, and flags statistical anomalies for audit review.

## 🛠️ Key Audit & Analytical Steps
1. **Automated Ledger Hygiene (`Pandas`):**
   - Detected and removed **5 duplicate invoice entries** (`Transaction_ID` deduplication) to prevent double vendor payouts.
   - Filtered out **2 invalid/negative accounting entries** (`<= 0 INR`).
   - Flagged missing manager sign-offs as `UNAPPROVED_FLAG` for internal control compliance.
2. **Cost-Center Spend Breakdown (`ACCA Accounting Lens`):**
   - Aggregated total spend, transaction volume, and average ticket size across 5 departments (`IT Infrastructure`, `Marketing`, `Operations`, `Finance & Legal`, `HR`).
3. **Statistical Fraud & Anomaly Detection (`Z-Score > 3`):**
   - Flagged **3 high-risk outlier transactions** (`₹1,95,000` to `₹3,10,000` vs. `~₹25,000` baseline mean) and exported an audit-ready CSV (`flagged_anomalies_report.csv`).

## 📈 Executive Visual Dashboard
![Expense Audit Dashboard](expense_audit_dashboard.png)

## 💻 Tech Stack
- **Languages & Libraries:** Python, Pandas, NumPy, Matplotlib, Seaborn
- **Domain & Methodology:** ACCA Financial Controls, Z-Score Outlier Detection, Cost-Center Variance Analysis
