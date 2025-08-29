# 📊 Streaming Analytics: A/B Testing & Security Dashboard

## 📌 Project Overview
This project simulates a Disney+ / Hulu / ESPN+ style streaming analytics workflow, focusing on:

A/B Testing – evaluating the impact of a new security feature (Multi-Factor Authentication reminder) on churn and watch time.

Fraud & Security Analytics – detecting suspicious behaviors such as password sharing, unusual login locations, and excessive device usage.

End-to-End Analytics Cycle – from data preprocessing (Python, Pandas) → statistical analysis → visualization (Power BI).
---

## 🗂️ Dataset
Synthetic dataset (generated for this project) includes:  
- **users.csv** → user demographics, plan, signup date, device count  
- **ab_assignments.csv** → A/B test variant assignments (A = control, B = MFA reminder)  
- **subscriptions.csv** → subscription start/end, churn status, pricing  
- **watch_daily.csv** → daily watch minutes & sessions per user  
- **login_events.csv** → login timestamp, country, and device type  
- **payment_events.csv** → monthly payments & failures  

---

---

## ⚙️ Steps Performed

### 1. Data Preparation (Python, Pandas)  
- Loaded all CSVs into dataframes  
- Cleaned and aggregated KPIs  

### 2. A/B Testing Analysis  
- **Churn Rate by Variant (A vs B)**  
- **Average Daily Watch Time by Variant**  
- Used `groupby` and simple statistical tests to compare performance  

### 3. Security & Fraud Detection  
- Identified suspicious users:  
  - Logins from **3+ countries**  
  - Use of **5+ devices**  
  - Unusually high watch time (>160 mins/day)  
- Created a **Risk Score** combining these signals  

### 4. Dashboard Creation (Power BI)  
Exported results to CSV for visualization:  
- `churn_by_variant.csv`  
- `avg_watch_by_variant.csv`  
- `suspicious_logins_by_country.csv`  
- `top_risk_users.csv`  

---
---
📊 Results & Insights
🔹 Overall KPIs

Churn Rate: 16.1% of users churned during the period

Average Daily Minutes: 87.6 minutes per day

🔹 A/B Testing Outcomes

Churn by Variant:

A = 17.4% churn

B = 14.7% churn

✅ Variant B reduced churn by ~2.7 percentage points (~15% improvement)

Watch Time by Variant:

A = 84.8 minutes/day

B = 90.6 minutes/day

✅ Variant B increased watch time by ~7 minutes/day (~8% improvement)

🔹 Security & Fraud Findings

Suspicious Geo Logins: 1,676 users logged in from 3+ countries (possible password sharing).

Suspicious Devices: Many users logged in from 6–7 distinct devices, strong evidence of sharing.

---
---
💡 Business Recommendations

Roll out MFA Reminder (Variant B) → Proven to reduce churn and increase engagement.

Monitor Password Sharing Risks → Flag users with logins from 3+ countries or 5+ devices for review.

Develop Fraud Alerts Dashboard → Automate monitoring of anomalies to support content security teams.

---

## 🚀 Tech Stack  
- **Python** → Pandas, NumPy (analysis)  
- **Power BI** → dashboard visualization  
- **SQL-like queries** (via Pandas groupby & aggregations)  
- **Data** → synthetic dataset (~5,000 users across 3 months)  

---

## 📂 Repository Structure
```
├── code.ipynb                # Python notebook with analysis
├── churn_by_variant.csv       # A/B test churn results
├── avg_watch_by_variant.csv   # A/B test engagement results
├── suspicious_logins_by_country.csv # Security anomalies
├── top_risk_users.csv         # Risk scoring table
├── dashboard.pbix             # Power BI dashboard file
└── README.md                  # Project documentation
```

---

## 🎯 How to Run  
1. Clone this repo or download files.  
2. Open `code.ipynb` in Jupyter/VS Code and run step by step.  
3. Open `dashboard.pbix` in Power BI Desktop to view the dashboard.  

---

✨ This project demonstrates real-world **data analyst skills** relevant to streaming/media companies like Disney, Netflix, and Hulu.  
