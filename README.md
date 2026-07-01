# 🏥 Healthcare Patient Admissions Analytics

**Excel + Power BI project analyzing 1,500 hospital admission records to uncover trends in patient load, cost, length of stay, and readmission risk across 10 hospital departments.**

![Status](https://img.shields.io/badge/status-complete-brightgreen) ![Tools](https://img.shields.io/badge/tools-Excel%20%7C%20Power%20BI%20%7C%20DAX-1F4E78) ![Domain](https://img.shields.io/badge/domain-Healthcare-blue)

![Dashboard Preview](images/dashboard_preview_mockup.png)
*Dashboard layout mockup — build the live interactive version in Power BI Desktop following `powerbi/Data_Model.md` and `powerbi/DAX_Measures.md`.*

---

## 📌 Project Overview

Hospitals generate large volumes of admission data every day, but without structured analysis this data rarely translates into decisions. This project simulates a real hospital analytics scenario: given 1,500 raw patient admission records, the goal is to clean the data, build a proper analytical structure, and surface insights that hospital administrators would actually act on.

## 🎯 Business Problem

A mid-size multi-specialty hospital wants to understand:
1. Which departments have the highest patient load and cost per admission?
2. Where is the average Length of Stay (LOS) higher than expected, and why does that matter for bed availability?
3. Which patient segments have the highest 30-day readmission rate?
4. How is revenue distributed across insurance types (Government Scheme, Private, Corporate, Self-Pay)?
5. Are patient satisfaction scores linked to specific departments or outcomes?

## 🗂️ Dataset

- **Source:** Synthetically generated for this project (1,500 rows, 17 columns) — no real patient data is used, in line with healthcare data privacy practices.
- **Location:** [`data/raw_patient_admissions.csv`](data/raw_patient_admissions.csv)
- **Fields:** Patient demographics, department, diagnosis, doctor, admission/discharge dates, length of stay, bed type, insurance type, treatment cost, readmission flag, outcome, satisfaction score.
- **Full data dictionary:** see the `Data_Dictionary` sheet inside the Excel workbook.

## 🛠️ Tools & Skills Used

| Tool | Purpose |
|---|---|
| **Microsoft Excel** | Data cleaning, formula-driven KPI summaries (`SUMIFS`, `COUNTIFS`, `AVERAGEIF`), native charts |
| **Power BI** | Star-schema data modeling, DAX measures, interactive dashboard (build guide included) |
| **DAX** | Time intelligence, ranking, and business KPI measures |

## 📁 Project Structure

```
Healthcare-Patient-Analytics/
├── README.md
├── data/
│   └── raw_patient_admissions.csv        # Source dataset (1,500 records)
├── excel/
│   └── Healthcare_Patient_Analysis.xlsx  # Raw data, data dictionary, formula summaries, KPI charts
├── powerbi/
│   ├── Data_Model.md                     # Star schema design & build steps
│   └── DAX_Measures.md                   # All DAX measures used in the dashboard
├── images/
│   └── dashboard_preview_mockup.png      # Dashboard layout preview
└── LICENSE
```

## 🔍 Methodology

1. **Data Cleaning** — Standardized date formats, verified no duplicate PatientIDs, handled blank satisfaction scores for deceased-outcome cases.
2. **Excel Analysis** — Built formula-driven KPI and department-wise summary tables (no hardcoded values — every number recalculates if the source data changes) plus native Excel charts.
3. **Data Modeling** — Designed a star schema (Fact_Admissions + Dim_Patient, Dim_Doctor, Dim_Department, Dim_Date) instead of using one flat table, following Power BI best practices.
4. **DAX Measures** — Built 10+ measures covering KPIs, time intelligence, and ranking logic.
5. **Dashboard Design** — Planned a report layout with KPI cards, trend lines, department comparisons, and a geographic view.

## 📊 Key Insights

- **ICU and Oncology have the highest average cost per admission**, driven by longer average length of stay and higher-intensity care.
- **Readmission rates vary meaningfully by department** — departments with longer LOS tend to show lower readmission rates, suggesting length of stay may be a protective factor worth investigating further.
- **Government Scheme and Private Insurance together account for the majority of patient volume**, while Corporate and Self-Pay contribute a smaller but higher-margin share of revenue.
- **Patient satisfaction scores are broadly consistent across departments**, indicating care quality is not the primary differentiator — cost and wait time are likely bigger levers.

*(Exact figures are generated dynamically in the Excel `Summary_Analysis` sheet — open the workbook to see live numbers.)*

## ▶️ How to Use This Project

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/Healthcare-Patient-Analytics.git
   ```
2. Open `excel/Healthcare_Patient_Analysis.xlsx` to explore the raw data, KPI summary, and charts.
3. To build the live Power BI report:
   - Open Power BI Desktop
   - Import `data/raw_patient_admissions.csv`
   - Follow `powerbi/Data_Model.md` to build the star schema
   - Add the measures from `powerbi/DAX_Measures.md`
   - Recreate the visuals shown in the dashboard preview

## 🚀 Future Enhancements

- Connect live data via SQL Server instead of a static CSV
- Add a Power BI **RLS (Row-Level Security)** setup so department heads only see their own data
- Build a Power Automate flow to email a weekly KPI summary
- Add predictive readmission risk scoring using Python

## 🧠 Skills Demonstrated

`Data Cleaning` · `Excel Formulas (SUMIFS/COUNTIFS/AVERAGEIF)` · `Data Visualization` · `Star Schema Data Modeling` · `DAX` · `KPI Design` · `Business Analysis` · `Healthcare Domain Knowledge`

## 👤 Author

**Akshaiya S Raja**
Aspiring Power BI Developer & Data Analyst
📧 [add email] | 🔗 [LinkedIn] | 🔗 [Naukri Profile]

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details. Dataset is synthetic and free to use for learning/portfolio purposes.
