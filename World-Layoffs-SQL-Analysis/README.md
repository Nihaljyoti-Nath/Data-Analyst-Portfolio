# 🌍 World Layoffs Analysis | SQL

![Built with MySQL](https://img.shields.io/badge/Built%20with-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Status Complete](https://img.shields.io/badge/Status-Complete-2EAD52?style=for-the-badge)
![Domain Workforce Analytics](https://img.shields.io/badge/Domain-Workforce%20Analytics-1677B8?style=for-the-badge)

## 📌 Overview

An end-to-end SQL project focused on cleaning, transforming, and analyzing a global company layoffs dataset using MySQL.

The project is divided into two stages: **Data Cleaning** and **Exploratory Data Analysis (EDA)**. It transforms raw records into a more consistent dataset and uses SQL queries to investigate layoff patterns across companies, industries, countries, and time periods.

## 🎯 Business Problem

Large-scale layoffs can reveal important patterns about changes in the business environment, workforce demand, and industry conditions. However, raw layoff records may contain duplicate entries, inconsistent categories, missing values, and dates stored in unsuitable formats, making reliable analysis difficult.

The objective of this project is to transform raw company layoff data into a structured, analysis-ready dataset and use SQL to identify where layoffs are concentrated, how they change over time, and which companies and industries are most affected.

This analysis focuses on answering practical business questions that can help analysts and researchers better understand workforce reduction trends across the global business landscape.

## 🔍 Business Questions

The analysis explores the following questions:

- Which companies recorded the largest individual layoff events?
- Which companies had the highest total number of layoffs?
- Which industries and countries experienced the greatest workforce reductions?
- How do layoffs vary across different company funding stages?
- How have layoffs changed from year to year?
- What do monthly layoff trends and cumulative totals reveal?
- Which companies ranked among the top three for layoffs in each year?
- Which companies experienced complete workforce reductions?

## 🧹 Data Cleaning

The raw dataset was prepared for analysis through the following steps:

- Created staging tables to preserve the original dataset.
- Identified and removed duplicate records using `ROW_NUMBER()` and window functions.
- Standardized company names by removing unnecessary whitespace.
- Standardized industry categories, including consolidating cryptocurrency-related labels.
- Cleaned inconsistent country values.
- Converted date values from text into the proper `DATE` format.
- Handled missing values and populated missing industry information using a self-join.
- Removed records with no available layoff figures.
- Removed temporary columns used during the cleaning process.

## 📊 Exploratory Data Analysis

After cleaning, SQL queries were used to investigate:

- **Layoff Extremes:** Identified maximum layoffs and companies with 100% workforce reductions.
- **Company Analysis:** Ranked companies by total layoffs and examined the largest individual layoff events.
- **Geographic Analysis:** Compared layoffs across locations and countries.
- **Industry Analysis:** Examined workforce reductions across different industries.
- **Funding Stage Analysis:** Explored layoffs across company funding stages.
- **Yearly Trends:** Analyzed how total layoffs changed over different years.
- **Company Rankings:** Used `DENSE_RANK()` to identify the top three companies by layoffs for each year.
- **Monthly Trends:** Examined monthly layoffs and calculated a rolling cumulative total using window functions.

## 🛠️ SQL Techniques Used

| Category | Techniques |
|---|---|
| Data Cleaning | `TRIM()`, `UPDATE`, `DELETE`, `ALTER TABLE` |
| Duplicate Handling | `ROW_NUMBER()`, CTEs |
| Data Transformation | `STR_TO_DATE()`, `LIKE`, `SUBSTRING()` |
| Data Exploration | `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY` |
| Aggregation | `SUM()`, `MAX()`, `MIN()`, `COUNT()` |
| Joins | Self-Join |
| Advanced SQL | CTEs, Window Functions, `DENSE_RANK()` |
| Trend Analysis | Rolling Totals using `SUM() OVER()` |

## 📁 Repository Structure

```text
02-World-Layoffs-SQL-Analysis/
│
├── data/
│   └── layoffs.csv
│
├── sql-scripts/
│   ├── 01-data-cleaning.sql
│   └── 02-exploratory-data-analysis.sql
│
└── README.md
```

## ⚙️ How to Use

1. Clone or download this repository.
2. Open MySQL Workbench and create a database named `world_layoffs`.
3. Import `data/layoffs.csv` into a table named `layoffs`.
4. Execute `01-data-cleaning.sql` to create and prepare the staging tables.
5. Select the `world_layoffs` database and execute `02-exploratory-data-analysis.sql`.
6. Run the queries to explore the results.

**Requirement:** MySQL 8.0 or later (for CTEs and window functions).

## 👨‍💻 Author

**Nihaljyoti Nath**

Data Analyst Portfolio | Excel • SQL • Tableau

- GitHub: [Nihaljyoti-Nath](https://github.com/Nihaljyoti-Nath)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/nihaljyoti-nath-0688a6289)