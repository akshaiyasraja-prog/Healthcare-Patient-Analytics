# Power BI Data Model — Healthcare Patient Admissions

This project uses a **star schema** design — the industry-standard approach for Power BI data modeling — instead of a single flat table. Building it this way (rather than dumping the raw CSV straight into a report) is what separates a fresher demo from a job-ready portfolio piece.

## Star Schema Design

```
                    ┌────────────────────┐
                    │   Dim_Date          │
                    │  DateKey (PK)        │
                    │  Date, Month, Year   │
                    │  MonthName, Quarter  │
                    └─────────┬────────────┘
                              │
┌───────────────┐    ┌────────┴────────────┐    ┌───────────────────┐
│  Dim_Patient    │────│  Fact_Admissions     │────│  Dim_Doctor         │
│  PatientID (PK) │    │  PatientID (FK)      │    │  DoctorName (PK)    │
│  Age, Gender    │    │  DoctorName (FK)      │    │  Department          │
│  City           │    │  DepartmentKey (FK)   │    └───────────────────┘
└───────────────┘    │  AdmissionDate (FK)   │
                       │  DischargeDate        │    ┌───────────────────┐
                       │  LengthOfStayDays     │────│  Dim_Department      │
                       │  TreatmentCostINR     │    │  DepartmentKey (PK)  │
                       │  InsuranceType        │    └───────────────────┘
                       │  Readmitted30Days     │
                       │  Outcome               │
                       │  SatisfactionScore     │
                       └───────────────────────┘
```

## Steps to Build This in Power BI Desktop

1. **Get Data** → import `data/raw_patient_admissions.csv`.
2. In **Power Query Editor**, split the single table into:
   - `Fact_Admissions` (transaction-level rows)
   - `Dim_Patient` (unique PatientID, Age, Gender, City)
   - `Dim_Doctor` (unique DoctorName, Department)
   - `Dim_Department` (unique Department list)
3. Create a `Dim_Date` table using DAX (see `DAX_Measures.md`) and mark it as a **Date Table** (Modeling → Mark as Date Table).
4. Build relationships (all 1-to-many, single direction) from each dimension table to `Fact_Admissions`.
5. Hide foreign key columns in the fact table from Report view to keep the field list clean.
6. Build measures (next file) in a dedicated `_Measures` table for organization.

## Why This Matters for Interviews

Recruiters and interviewers for BI roles frequently ask "flat table vs. star schema — why does it matter?" Being able to explain that star schemas improve query performance, simplify DAX, and avoid ambiguous filter propagation is a common fresher interview question — this project gives Akshaiya a real example to point to.
