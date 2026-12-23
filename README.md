# Accenture India – HR Analytics Dashboard (Power BI)

## 📌 Project Overview
An interactive, 5-page **Power BI Executive HR Analytics Dashboard** designed for **Accenture India**. Built with a custom `1440 x 900` pixel canvas, Accenture-branded UI/UX (Purple/Dark Purple/White/Grey palette), dynamic DAX measures, drill-down visuals, and a vertical left-sidebar page navigator, this project provides end-to-end visibility into workforce distribution, attrition drivers, compensation equity, talent performance, and executive health metrics.

---

## 🎯 Business Objectives
* **Workforce Visibility:** Track total headcount, active employees, tenure, gender ratio, and regional distribution across India.
* **Attrition & Retention Drivers:** Identify high-risk departments, exit tenure trends, age/job-level attrition, and geographic hotspots.
* **Compensation Equity:** Analyze total payroll (₹ Cr), average/median/highest salaries (LPA), salary bands, and experience-vs-pay correlation.
* **Performance & Learning:** Monitor performance ratings, promotion rates, high performers, and training completion rates.
* **Executive Decision-Making:** Consolidate all HR KPIs into a single strategic scorecard with traffic-light health indicators and key takeaways.

---

## 📂 Repository / Folder Structure
Accenture_HR_Analytics/
│
├── Datasets/                  # 11 cleaned CSV source files (Star Schema)
├── Dashboard/
│   └── Accenture_HR_Analytics.pbix
├── Assets/                    # Accenture logo, sidebar building image, icons
├── Screenshots/               # Exported PNG screenshots of all 5 dashboard pages
│   ├── 01_Workforce_Overview.png
│   ├── 02_Attrition_Retention.png
│   ├── 03_Compensation_Analytics.png
│   ├── 04_Performance_Promotion.png
│   └── 05_Executive_Summary.png
└── README.md

---

## 🗂️ Data Model & Preparation
* **Sources:** 11 CSV datasets covering employee demographics, departments, locations, job levels, dates, workforce history, performance, training, and recruitment.
* **Power Query Transformations:**
  * Standardized all ID columns (`EmployeeID`, `DepartmentID`, etc.) to `Text` data type to ensure clean relationship mapping.
  * Cleaned nulls, removed duplicates, and verified data types across all fact and dimension tables.
  * Created custom calculated columns (`Salary Band`, `Age Group`) for distribution analysis.
* **Architecture:** Star Schema with a centralized `_Measures` table for all DAX calculations.

---

## 📊 Dashboard Pages (5-Page Interactive Suite)

### 1. Workforce Overview
* **KPI Cards:** Total Employees, Active Employees, Attrition Rate %, Average Tenure, Gender Ratio (with YoY Reference Labels).
* **Visuals:** Employee Distribution by Department (Column Chart), Employee Distribution by Location (Bubble Map), Workforce Composition (Donut Chart), Hiring Trend (Line Chart with Year > Quarter > Month drill-down), and Workforce Summary Matrix (Business Unit > Department).

### 2. Attrition & Retention Analysis
* **KPI Cards:** Total Attritions, Attrition Rate %, Retention Rate %, Average Exit Tenure.
* **Visuals:** Attrition by Department (Bar Chart), Attrition by Job Level / Age Group (Column Chart), Attrition Trend (Line Chart), Attrition by Gender (Donut Chart), High-Risk Employee Segment Analysis (Treemap), Attrition by Location (Bubble Map), and Attrition Detail Table.

### 3. Compensation Analytics
* **KPI Cards:** Total Payroll (₹ Cr), Average Salary (LPA), Highest Salary (LPA), Median Salary (LPA), Employees Covered.
* **Visuals:** Salary Distribution by Band (Column Chart), Average Salary by Department (Bar Chart), Average Salary by Job Level (Column Chart), Salary vs Experience (Scatter Chart), Salary by Location (Bubble Map), Salary by Gender (Donut Chart), and Compensation Summary Matrix.

### 4. Performance & Promotion Analytics
* **KPI Cards:** Avg Performance Rating (`/ 5`), Promotion Rate %, High Performers, Training Completion %.
* **Visuals:** Performance Rating Distribution (Column Chart), Promotions by Department (Bar Chart), Training Completion Analysis (Donut Chart), Performance by Location (Bubble Map), Promotion Trend (Line Chart), and Talent Scorecard Matrix.

### 5. Executive Summary Dashboard
* **KPI Cards:** Total Employees, Attrition Rate %, Average Salary (LPA), Promotion Rate %, High Performers.
* **Visuals:** Employee Lifecycle Funnel, Workforce Cost by Department (Treemap), Attrition % vs Average Salary (Scatter Chart with average constant lines), Employee Distribution by Location (Bubble Map), and Department Health Scorecard Table with conditional traffic-light icons.

---

## 🧮 Key DAX Measures Used

// Workforce & Attrition
Retention Rate % = 1 - [Attrition Rate %]
Avg Exit Tenure = CALCULATE(AVERAGE(FactWorkforce[TenureYears]), FactWorkforce[IsActive] = 0)

// Compensation
Total Payroll (Cr) = DIVIDE(SUM(FactWorkforce[CurrentSalary]), 10000000, 0)
Highest Salary (LPA) = DIVIDE(MAX(FactWorkforce[CurrentSalary]), 100000, 0)
Median Salary (LPA) = DIVIDE(MEDIAN(FactWorkforce[CurrentSalary]), 100000, 0)
Min Salary (LPA) = DIVIDE(MIN(FactWorkforce[CurrentSalary]), 100000, 0)

// Performance & Executive Scorecard
Avg Performance Rating = AVERAGE(FactPerformance[PerformanceRating])
Promoted Employees = CALCULATE(COUNTROWS(FactPerformance), FactPerformance[PromotedFlag] = 1)
Promotion Rate % = DIVIDE([Promoted Employees], [Total Employees], 0)
High Performers = CALCULATE(COUNTROWS(FactPerformance), FactPerformance[HighPerformerFlag] = 1)
High Performer % = DIVIDE([High Performers], [Total Employees], 0)
Training Completion % = DIVIDE(CALCULATE(COUNTROWS(FactTraining), FactTraining[CompletedFlag] = 1), COUNTROWS(FactTraining), 0)

Health Score = 
ROUND(
    ((1 - [Attrition Rate %]) * 40) + 
    (DIVIDE([Avg Performance Rating], 5, 0) * 30) + 
    ([Training Completion %] * 30), 
0)

---

## 🎨 Design & UI/UX Specifications
* **Canvas Size:** `1440 x 900 px` (Custom 16:10 layout)
* **Typography:** `Segoe UI` (Consistent global font family)
* **Color Palette:**
  * Primary Accent (Accenture Purple): `#5C16C5`
  * Deep Sidebar Purple: `#1A0836`
  * Secondary / Hover Purple: `#461E96` / `#A78BFA`
  * Positive / Negative Indicators: `#16A34A` (Green) / `#DC2626` (Red)
  * Body Text & Cards: `#374151` (Dark Slate Grey) on `#FFFFFF` cards
* **Navigation:** Vertical **Page Navigator** inside the `175px` left sidebar with rounded active-state highlighting and custom section icons.

---

## 🛠️ Tools & Technologies
* **Microsoft Power BI Desktop** (Data Modeling, DAX, Interactive Visuals)
* **Power Query (M Language)** (ETL & Data Cleaning)
* **CSV Datasets** (HR & Operations Source Data)

---

## 🚀 How to Run This Project
1. Clone or download this repository.
2. Open `Dashboard/Accenture_HR_Analytics.pbix` in **Microsoft Power BI Desktop**.
3. If prompted for data source paths, update the folder path via **Transform data > Data source settings**.
4. Click **Refresh** to load the latest data.
5. Use **`Ctrl + Click`** on the left sidebar navigator buttons to switch seamlessly between all 5 pages.

---

## 👤 Author
* **Kishan Mahendrabhai Lota**
* Data Analytics & Business Intelligence Portfolio Project
