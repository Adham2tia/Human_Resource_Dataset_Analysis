# 📊 DataForge — HR Workforce & Retention Analytics



## 📌 Project Overview
**DataForge HR Analytics** is an end-to-end Business Intelligence and Data Analysis graduation project developed under the **Digital Egypt Builders Initiative (DEPI)**. 

The project analyzes **1,470 employee records** and **6,709 historical performance reviews (2012–2022)** to uncover the root causes behind employee attrition, evaluate workplace satisfaction and appraisal bias, measure training ROI, and align compensation with departmental budgets.

---

## 🏗️ Data Architecture & Schema
The data warehouse follows a **Star & Snowflake Schema** designed for scalable analytical querying and Power BI modeling:

* **Fact Table:**
  * `Fact_PerformanceReview` (6,709 records): Tracks multi-year review metrics, satisfaction scores, manager vs. self ratings, training utilization, salary increases, and post-review promotions.
* **Core & Lookup Dimension Tables:**
  * `Dim_Employee` (1,470 records): Master employee profiles, demographics, tenure bands, overtime status, travel frequency, salary bands, and termination details.
  * `Dim_Department` (3 departments: Technology, Sales, Human Resources) & annual budgets.
  * `Dim_JobRole` (13 job roles with job levels and min/max salary ranges).
  * `Dim_Date` (4,016 calendar records supporting hire, review, and termination timelines).
  * `Dim_State` (California, Illinois, New York), `Dim_EducationLevel`, `Dim_RatingLevel`, and `Dim_SatisfactionLevel`.
* **Measures Table:**
  * `KPIs`: Dedicated DAX measures table housing attrition rates, gender pay gap %, rating gaps, training utilization %, and SVG micro-visualizations.

---

## 🔄 End-to-End Data Pipeline

### 1. Data Cleaning & Validation (`Python`)
* Automated ingestion and schema verification across all 9 raw CSV tables using `pandas` and `pathlib`.
* Standardized text formatting, stripped trailing whitespaces, and converted empty strings to proper `NaN` values.
* Validated primary/foreign key integrity (`0` orphan records) and enforced logical business rules (age bounds, non-negative salaries, tenure consistency, and 1–5 rating scales).
* Engineered lookup mappings (`EducationLevelName`) and aggregated employee-level review summaries (`1,280` reviewed employees) for downstream validation.

### 2. Business Analysis (`SQL Server`)
Answered 10 core HR business questions using T-SQL (`JOIN`s, `CASE` segmentation, `DATEDIFF`, subqueries, and window/self-joins):
* High-risk attrition profiling by department, overtime, travel frequency, distance from home, and tenure band.
* First-year (0–365 days) early attrition rates by hire cohort and termination reason.
* Satisfaction comparison between active employees and leavers based on their latest review.
* Gender pay equity analysis within identical job roles and job levels.
* Salary range positioning (`Below`, `Low`, `Middle`, `High`, `Above`) and its correlation with turnover.
* Manager appraisal bias detection (`SelfRating - ManagerRating` gap analysis).
* Impact of training utilization (`Low`, `Medium`, `High`) on year-over-year manager rating improvements.
* Departmental payroll cost vs. annual budget utilization.

### 3. Interactive Dashboard (`Power BI`)
Built a 4-page executive suite in Power BI featuring custom SVG visuals, dynamic slicers, and decomposition trees:
1. **Workforce Overview:** Headcount (`1,470`), active vs. leavers (`1,233` vs. `237`), attrition decomposition tree, demographics, and 10-year attrition trends.
2. **Attrition Analysis:** Deep dive into overtime (`30.53%`), travel frequency, tenure distribution, job-level salary/tenure bubbles, and departure reasons.
3. **Performance & Engagement:** Satisfaction trends (`2012–2022`), manager vs. self rating gaps by department, and training utilization by role.
4. **Compensation & Career Growth:** Total payroll (`$147M`), median salary (`$71K`), gender pay gap (`-2%`), role salary benchmarking, and departmental budget utilization.

---

## 💡 Key Insights & Actionable Recommendations

| Focus Area | Key Insight | Recommended Action Plan |
| :--- | :--- | :--- |
| **Workforce & Tenure** | Overall attrition is **16% (237 leavers)**, driven heavily by **first-year exits (61 employees)** and high turnover in **Sales Reps (39.8%)** and **Data Scientists (62 leavers)**. | Restructure the first-year onboarding plan and set realistic quarterly quotas for new Sales Representatives. |
| **Burnout Drivers** | **Overtime** doubles attrition risk to **30.53% (127 leavers)**, while **frequent travelers** leave at **24.91%** vs. just **8%** for non-travelers. | Cap monthly overtime hours per team and shift non-essential client travel to virtual meetings. |
| **Career Stagnation** | **495 employees** waited **5+ years without a promotion**, pushing well-paid talent (**$82K avg salary**) to exit for **Better Offers (59)** and **Relocation (59)**. | Establish clear 3-year promotion tracks and introduce hybrid/remote flexibility to prevent relocation exits. |
| **Performance & Bias** | Workplace satisfaction declined steadily through 2022 (environment fell from **4.04 to 3.70**), while self-ratings exceed manager ratings by **~0.52 points**. | Standardize quarterly KPI rubrics to align evaluations and run bi-annual engagement pulse surveys. |
| **Training ROI** | Training utilization averages **~61%** across departments, leaving **~39%** of programs unused—lowest among **HR Executives (50.9%)** and **ML Engineers (57.4%)**. | Embed mandatory role-specific training hours into annual Individual Development Plans (IDPs). |
| **Budget & Pay** | Total payroll (**$147M**) uses **73%** of the **$201M** budget, yet **75% to 91%** of employees across every pay band earn below their role average. | Reallocate part of the **$54M budget surplus** to adjust under-market salaries for top-rated performers. |

---

## 📂 Repository Structure
```text
├── Data/                     # Cleaned CSV datasets & final_HR.bak database backup
├── Python_Cleaning/          # hr_workforce_Cleaned.ipynb (Data validation & preprocessing)
├── SQL_Business_Questions/   # SQLQuery1 HR .sql (10 business analytical queries)
├── PowerBI_Dashboard/        # HR Analytics .pbix file & Data Model schema
├── Presentation/             # DataForge HR Analytics Graduation Project (.pptx)
└── README.md                 # Project documentation
