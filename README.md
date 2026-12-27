# TalentPulse — Odoo + ML + Power BI Attrition & Risk Analytics

> Built this for **Al-Sharq Logistics & Tech Solutions** to connect Odoo HR data, an XGBoost attrition model, and a Power BI executive dashboard in one clean pipeline. No guesswork—just actual signals from attendance, leave, and tenure.
> Note: Al-Sharq Logistics & Tech Solutions is a fictional company created for this portfolio project. All employee records, attendance logs, and metrics are 100% synthetic.

---

## 1️⃣ Step 1: Data Source & Extraction (Odoo HR)
Pulled employee records, attendance logs, and leave requests for **500 employees** across **6 departments** and Saudi branches (Riyadh, Jeddah, Dammam, Khobar).

* **Observation Window:** `2025-01-01` to `2025-06-30` (6-month snapshot, `1,032h` baseline per employee)
* **Attendance Logs:** ~52,812 records (**41,257** overtime-flagged entries)
* **Leave Requests:** ~3,500 records
* **Target Variable:** Historical attrition (`408 Active` | `92 Exited`, **18.4%** rate)

**Why it's set up this way:** Scoping the attendance pull to Jan–Jun 2025 keeps the database fast and gives a consistent baseline across everyone instead of mixing in empty future dates.

<img width="1280" height="1084" alt="image" src="https://github.com/user-attachments/assets/0775f39b-f9db-4d7a-987e-b69d6b2235ff" />

---

## 2️⃣ Step 2: Data Prep & Feature Engineering (Python)
Cleaned the raw exports, handled missing values, and turned HR logs into features that actually mean something for retention:
* `tenure_days` (anchored to `2025-06-30` for active staff so future dates don't leak)
* `Avg Daily Overtime Hrs`
* `Years Since Promotion`
* `Cohort Status` (`Active Watchlist` vs. `Historical Exit`)

**How the leakage fix worked:** Earlier, using a future reference date for active employees accidentally gave the model a shortcut to who already left (`1.0000` ROC-AUC). Anchoring tenure to the end of the `2025-06-30` window forces the model to learn real patterns instead of cheating.

<img width="700" height="1011" alt="image" src="https://github.com/user-attachments/assets/1f649c89-7d00-4039-b823-0d2269178fee" />

---

## 3️⃣ Step 3: Attrition Risk Modeling (XGBoost)
Trained an **XGBoost** classifier to score every employee (`attrition_risk_score`) and bucket them into `High`, `Medium`, and `Low` tiers (`391` Low, `17` Medium, `92` High), then exported `attrition_risk_watchlist.csv` and `TalentPulse_PowerBI_Ready.xlsx`.

* **Model Check:** **0.8747 ROC-AUC** after removing the date leak—realistic, defensible, and way more useful in an interview than a fake 1.00.
* **Why XGBoost worked here:** Tabular HR data has non-linear interactions (like overtime piling up on specific roles or departments), and gradient-boosted trees handle mixed numeric/categorical signals without over-smoothing.

<img width="446" height="374" alt="image" src="https://github.com/user-attachments/assets/14519c0a-1074-4d50-9c84-6f1818bd3668" />

---

## 4️⃣ Step 4: Power BI Executive Dashboard
Hooked the scored outputs into Power BI with a custom theme (`TalentPulse_Executive_Pro_Theme_Fixed.json`) and cross-filtering slicers for **Department**, **Location**, **Risk tier**, and **Watchlist view**.

### Overview — All Employees (500)
* **Attrition Rate:** **18.4%** (92 exited, 408 active)
* **Top Risk Department:** **Warehouse & Logistics** at **35.2% (25 of 71)**
* **Avg Daily Overtime:** **0.92 hrs** (Exited: 1.39 hrs | Active: 0.81 hrs)

**What's happening here:** Overtime is noticeably higher among people who exited (`1.39 hrs` vs `0.81 hrs`), which backs up the watchlist instead of treating attrition as random.

<img width="1920" height="1245" alt="TalentPulse_Filtered_01_All" src="https://github.com/user-attachments/assets/94f1fd93-b1a8-48c9-8d9d-c419fb388dd9" />

### Filtered View — High Risk Exits (92)
* Validates that the watchlist surfaces historical exits and high-risk profiles at the top.

**Why this matters:** Before HR can act on a score, they need proof the ranking actually concentrates known exits and high-risk profiles where they'll look first.

<img width="1920" height="1245" alt="TalentPulse_Filtered_02_HighRisk" src="https://github.com/user-attachments/assets/e363f1a0-8e1f-4c41-8520-69a6a6d04ffe" />

### Filtered View — Dammam Branch (106)
* **Attrition Rate:** **20.8%** (22 exited, 84 active) — Warehouse & Logistics peaks at **35.7%**.

**Takeaway:** Branch averages hide local pressure—Dammam sits above the company baseline mostly because logistics there is running hot.

<img width="1920" height="1245" alt="TalentPulse_Filtered_03_Dammam" src="https://github.com/user-attachments/assets/e491b558-58ce-4655-bb28-510f0363fb69" />

### Filtered View — Engineering & IT (79)
* **Attrition Rate:** **16.5%** (13 exited, 66 active) — below the 18.4% company baseline.

**Takeaway:** Not every technical/ops slice is on fire—filtering lets leadership separate structural retention problems from normal churn.

<img width="1920" height="1245" alt="TalentPulse_Filtered_04_Engineering_IT" src="https://github.com/user-attachments/assets/a8daf582-1474-4441-ad8b-6ba121780e5d" />
