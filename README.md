# TalentPulse — Odoo + ML + Power BI Attrition & Risk Analytics

> End-to-end workforce analytics pipeline for **Al-Sharq Logistics & Tech Solutions**, combining **Odoo HR** operational data, **XGBoost** attrition risk scoring, and an interactive **Power BI** executive dashboard.

<img width="1277" height="1310" alt="image" src="https://github.com/user-attachments/assets/918d4305-2716-4eb4-a3b3-b8ea0e7ee3d9" />

---

## 📌 Business Problem
Historical turnover across **500 employees** (6 departments, ~52,812 attendance logs, and ~3,500 leave requests) reached **18.4%**. Leadership needed a single view to:
1. Identify which departments and branches drive the highest attrition.
2. Spot early warning signals (overtime load, promotion stagnation).
3. Turn model predictions into a prioritized **HR Retention Watchlist**.

---

## 🏗️ Architecture & Workflow
`Odoo HR` → `Python ETL & Feature Engineering` → `XGBoost Risk Model` → `Power BI Executive Dashboard`

---

## 1️⃣ Step 1: Data Source & Extraction (Odoo HR)
Extracted employee master records, attendance logs, and leave requests covering **500 employees** across **6 departments** and multiple Saudi branches (Riyadh, Jeddah, Dammam, Khobar).

* **Attendance Logs:** ~52,812 records
* **Leave Requests:** ~3,500 records
* **Target Variable:** Historical attrition (`408 Active` | `92 Exited`, **18.4%** rate)

<img width="1280" height="1084" alt="image" src="https://github.com/user-attachments/assets/0775f39b-f9db-4d7a-987e-b69d6b2235ff" />

---

## 2️⃣ Step 2: Data Prep & Feature Engineering (Python)
Cleaned raw exports, handled missing values, and engineered retention signals including:
* `Avg Daily Overtime Hrs`
* `Years Since Promotion`
* `Cohort Status` (`Active Watchlist` vs. `Historical Exit`)

<img width="700" height="1011" alt="image" src="https://github.com/user-attachments/assets/1f649c89-7d00-4039-b823-0d2269178fee" />


---

## 3️⃣ Step 3: Attrition Risk Modeling (XGBoost)
Trained an **XGBoost** classifier to generate employee-level risk scores (`attrition_risk_score`) and actionable tiers (`High`, `Medium`, `Low`), exported to `attrition_risk_watchlist.csv` and consolidated into `TalentPulse_PowerBI_Ready.xlsx`.

> **Image Placeholder:** *Replace with a screenshot of your model evaluation (confusion matrix, ROC-AUC, or feature importance chart).*
<img width="446" height="374" alt="image" src="https://github.com/user-attachments/assets/14519c0a-1074-4d50-9c84-6f1818bd3668" />


---

## 4️⃣ Step 4: Power BI Executive Dashboard
Built an interactive Power BI dashboard using a custom schema-valid theme (`TalentPulse_Executive_Pro_Theme_Fixed.json`) with cross-filtering slicers for **Department**, **Location**, **Risk tier**, and **Watchlist view**.

### Overview — All Employees (500)
* **Attrition Rate:** **18.4%** (92 exited, 408 active)
* **Top Risk Department:** **Warehouse & Logistics** at **35.2% (25 of 71)**
* **Avg Daily Overtime:** **0.92 hrs** (Exited: 1.39 hrs | Active: 0.81 hrs)

![All Employees Dashboard](assets/04_dashboard_all_employees.png)

### Filtered View — High Risk Exits (92)
* Validates that the watchlist surfaces historical exits and high-risk profiles at the top.

![High Risk Exits View](assets/05_dashboard_high_risk.png)

### Filtered View — Dammam Branch (106)
* **Attrition Rate:** **20.8%** (22 exited, 84 active) — Warehouse & Logistics peaks at **35.7%**.

![Dammam Branch View](assets/06_dashboard_dammam.png)

### Filtered View — Engineering & IT (79)
* **Attrition Rate:** **16.5%** (13 exited, 66 active) — below the 18.4% company baseline.

![Engineering & IT View](assets/07_dashboard_engineering_it.png)

---

## 📂 Repository Structure
```text
TalentPulse/
├── assets/
│   ├── 01_odoo_hr_data.png
│   ├── 02_python_eda.png
│   ├── 03_xgboost_model_eval.png
│   ├── 04_dashboard_all_employees.png
│   ├── 05_dashboard_high_risk.png
│   ├── 06_dashboard_dammam.png
│   └── 07_dashboard_engineering_it.png
├── data/
│   ├── attrition_risk_watchlist.csv
│   └── TalentPulse_PowerBI_Ready.xlsx
├── powerbi/
│   ├── TalentPulse.pbip / .pbix
│   └── TalentPulse_Executive_Pro_Theme_Fixed.json
├── src/
│   └── train_attrition_model.py
└── README.md
