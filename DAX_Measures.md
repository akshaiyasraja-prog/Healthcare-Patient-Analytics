# DAX Measures — Healthcare Patient Admissions Dashboard

Create a dedicated table called `_Measures` (Modeling → New Table → `_Measures = { }`) and add all measures below to it. Keeping measures in their own table (instead of scattered across data tables) is a Power BI best practice worth mentioning in interviews.

## Date Table
```dax
Dim_Date =
ADDCOLUMNS (
    CALENDAR ( DATE(2024,1,1), DATE(2025,12,31) ),
    "Year", YEAR([Date]),
    "MonthNumber", MONTH([Date]),
    "MonthName", FORMAT([Date], "MMM"),
    "Quarter", "Q" & FORMAT([Date], "Q")
)
```

## Core KPIs

```dax
Total Admissions = COUNTROWS(Fact_Admissions)

Total Revenue = SUM(Fact_Admissions[TreatmentCostINR])

Average Length of Stay = AVERAGE(Fact_Admissions[LengthOfStayDays])

Average Satisfaction Score = AVERAGE(Fact_Admissions[SatisfactionScore])

Readmission Rate % =
DIVIDE(
    CALCULATE(COUNTROWS(Fact_Admissions), Fact_Admissions[Readmitted30Days] = "Yes"),
    COUNTROWS(Fact_Admissions)
)

Recovery Rate % =
DIVIDE(
    CALCULATE(COUNTROWS(Fact_Admissions), Fact_Admissions[Outcome] = "Recovered"),
    COUNTROWS(Fact_Admissions)
)

Average Cost per Admission = DIVIDE([Total Revenue], [Total Admissions])
```

## Time Intelligence

```dax
Admissions MTD =
TOTALMTD([Total Admissions], Dim_Date[Date])

Admissions Prior Month =
CALCULATE([Total Admissions], DATEADD(Dim_Date[Date], -1, MONTH))

Revenue MoM Growth % =
DIVIDE([Total Revenue] - [Admissions Prior Month], [Admissions Prior Month])
```

## Ranking / Comparative Measures

```dax
Department Rank by Admissions =
RANKX(ALL(Dim_Department[Department]), [Total Admissions], , DESC)

High Cost Flag =
IF([Average Cost per Admission] > 50000, "High Cost", "Standard")
```

## Suggested Visuals per Measure

| Visual | Measures Used |
|---|---|
| KPI Cards (top row) | Total Admissions, Total Revenue, Avg LOS, Readmission Rate %, Avg Satisfaction |
| Bar chart — Patients by Department | Total Admissions × Dim_Department |
| Line chart — Monthly Admission Trend | Total Admissions × Dim_Date[MonthName] |
| Donut chart — Revenue by Insurance Type | Total Revenue × InsuranceType |
| Matrix — Department vs Outcome | Total Admissions, Recovery Rate % |
| Map — Admissions by City | Total Admissions × City |
| Gauge — Readmission Rate % | vs. target of 10% |

## Interview Tip

Be ready to explain `DIVIDE()` vs `/` (DIVIDE handles divide-by-zero gracefully — this is one of the most commonly asked fresher DAX questions) and the difference between `CALCULATE` and a plain aggregation.
