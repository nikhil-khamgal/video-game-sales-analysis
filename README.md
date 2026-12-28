# 🎮 Video Game Sales & Market Performance Analysis | MySQL

##  Project Overview

This project focuses on analyzing historical video game sales data using **MySQL** to identify market trends, top-performing games, platform performance, genre popularity, publisher efficiency, and regional sales patterns.

The analysis covers **16,448 records** and uses SQL-based data cleaning, exploratory data analysis (EDA), aggregations, CTEs, and window functions to answer business-driven questions and generate meaningful insights.

##  Business Objectives

The main objective is to understand historical video game market performance by answering key business questions:

- Which games generated the highest global sales?
- Which platforms and genres performed best?
- Which publishers generated the highest sales?
- Which publishers achieved the highest average sales per game?
- How do gaming preferences differ across regions?
- How have global sales changed over the years?
- Is there an association between critic scores and game sales?
- How concentrated are sales among the top-performing games?

## 📂 Dataset

**Dataset:** Video Games Sales as of December 22, 2016

**Total Records:** 16,448 (after cleaning)

**Key Columns:**
- Name – Video game title
- Platform – Gaming platform
- Year_of_Release – Release year
- Genre – Game category
- Publisher – Game publisher
- NA_Sales – North American sales
- EU_Sales – European sales
- JP_Sales – Japanese sales
- Other_Sales – Other regions' sales
- Global_Sales – Worldwide sales
- Critic_Score – Professional critic rating
- User_Score – User rating

*Note: Sales values are measured in millions of units.*

##  Tools & Technologies

- **Database:** MySQL
- **SQL Environment:** MySQL Workbench
- **Language:** SQL
- **Dataset Format:** CSV

##  Project Workflow

1. Database creation and dataset import.
2. Data inspection and structure validation.
3. Identification and treatment of missing values.
4. Data type conversion and transformation.
5. Post-cleaning validation.
6. Exploratory data analysis using SQL.
7. Business performance analysis.
8. Insights and business recommendations.

##  Data Cleaning & Preparation

Performed data cleaning using SQL queries:

- Inspected records and column data types using `DESCRIBE`.
- Identified blank and missing values.
- Converted blank values into `NULL` where appropriate.
- Converted `Critic_Count` and `User_Count` into integer data types.
- Converted `Critic_Score` into a decimal data type.
- Removed records with missing game names.
- Validated the cleaned dataset using record counts and NULL checks.

##  SQL Analysis & Business Questions

The project covers the following analytical areas:

| Analysis Area | Business Objective |
|---|---|
| Global Sales Analysis | Understand overall market performance |
| Top-Selling Games | Identify highest-revenue titles by sales volume |
| Platform Performance | Compare gaming platforms |
| Genre Analysis | Identify popular game categories |
| Publisher Performance | Evaluate publisher sales |
| Publisher Efficiency | Compare average sales per game |
| Regional Analysis | Understand geographical preferences |
| Year-wise Trends | Track historical sales performance |
| Platform Leadership | Compare platforms across release years |
| Critic Score Analysis | Explore rating and sales associations |
| Sales Concentration | Measure the contribution of top-selling games |
| Advanced SQL Analysis | Apply ranking, CTEs and window functions |

## 💡 Key Business Insights

**1. Global Market Performance**
- Total global sales reached approximately 8,818.92 million units.
- North America was the largest regional market.

**2. Top-Selling Game**
- Wii Sports recorded the highest global sales at 82.53 million units.

**3. Platform Performance**
- PlayStation 2 (PS2) led platforms with 1,233.46 million units in global sales.

**4. Genre Performance**
- Action was the leading genre with 1,717.63 million units in global sales.

**5. Publisher Performance**
- Nintendo recorded the highest publisher sales at 1,786.72 million units.

**6. Regional Preferences**
- Action and Sports performed strongly in North America and Europe.
- Role-Playing games showed particularly strong performance in Japan.

**7. Historical Sales Trends**
- The dataset recorded its highest annual global sales in 2008, at 671.79 million units.

**8. Critic Score Analysis**
- Games with higher critic scores showed higher average sales in the analyzed dataset. This indicates an association, not causation.

**9. Sales Concentration**
- The top 10 best-selling games contributed approximately 4.17% of total global sales.

##  Advanced SQL Concepts Applied

- Aggregate Functions: `SUM()`, `AVG()`, `COUNT()`
- Conditional Logic: `CASE WHEN`
- Filtering and Grouping: `WHERE`, `GROUP BY`, `HAVING`
- Data Cleaning: `TRIM()`, `IS NULL`, `UPDATE`, `DELETE`
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions: `RANK()`, `LAG()`
- `PARTITION BY`
- `UNION ALL`
- Cumulative Sales and Market Share Calculations

##  Business Recommendations

Based on the historical analysis:

1. Consider regional gaming preferences when planning market strategies.
2. Evaluate platform-specific genre performance before prioritizing game development.
3. Compare average sales per game alongside total publisher sales to understand portfolio efficiency.
4. Monitor historical genre and platform trends when evaluating market opportunities.
5. Consider critic reception as one of several indicators when studying game performance.

##  Repository Structure

```text
video-game-sales-analysis/
│
├── Video_Games_Sales_as_at_22_Dec_2016.csv
│
├── video-game-sales-analysis.sql
│
└── README.md
```

##  How to Run the Project

1. Clone or download this repository.
2. Open MySQL Workbench.
3. Create or select the `video_game` database.
4. Import the CSV dataset into a table named `video_games`.
5. Open `video-game-sales-analysis.sql`.
6. Execute the SQL sections in sequence.
7. Review the business analysis queries and their outputs.

##  Skills Demonstrated

- SQL Data Cleaning
- Exploratory Data Analysis
- Business Problem Solving
- Sales Performance Analysis
- Data Aggregation
- Window Functions
- Market and Regional Analysis
- Data Interpretation



[GitHub Profile](https://github.com/nikhil-khamgal)

---

*This project was developed as part of my Data Analytics portfolio to strengthen my practical SQL and business analysis skills.*
