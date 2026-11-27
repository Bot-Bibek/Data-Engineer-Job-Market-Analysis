# Data Engineer Job Market Analysis (SQL)

## 📌 Project Overview

This project explores the data engineering job market using real-world job posting data and SQL. The goal is to understand which technical skills are most востребованные in the industry, which skills are associated with higher salaries, and which skills offer the best balance between job demand and earning potential.

Using DuckDB, I performed SQL-based analysis across multiple related tables to extract meaningful insights about current data engineering job market trends.

The project focuses on answering three important questions:

1. Which technical skills are most frequently required in data engineering job postings?
2. Which skills are associated with the highest average salaries?
3. Which skills provide the best combination of market demand and salary potential?

## Project Objectives

- Identify the most demanded technical skills for data engineering positions.
- Analyze salary distributions across different technical skills.
- Compare skill demand with salary potential.
- Practice writing analytical SQL queries using real-world datasets.
- Extract insights that can support data-driven career decisions.

## Technologies Used

| Technology | Purpose |
|---|---|
| SQL | Data querying and analysis |
| DuckDB | Analytical query engine |
| VS Code | SQL development environment |
| Git & GitHub | Version control and project documentation |

## Dataset & Data Model

The analysis uses a relational dataset containing job postings, company information, and required technical skills.

The database consists of the following tables:

- **job_postings_fact:** Contains job posting information, including job titles, salaries, locations, and work arrangements.
- **company_dim:** Contains company-related information.
- **skills_dim:** Contains technical skill names and categories.
- **skills_job_dim:** Connects job postings with their required skills through a many-to-many relationship.

### Database Relationships

The project uses a relational data model involving fact, dimension, and bridge tables to analyze job postings and their associated skills.

## Analysis & SQL Queries

The project consists of three main analytical SQL queries.

### 1. Top Demanded Skills

**Objective:** Identify the most frequently requested technical skills in remote data engineering job postings.

**SQL concepts applied:**
- INNER JOIN
- COUNT()
- GROUP BY
- ORDER BY
- LIMIT
- WHERE filtering

**Expected outcome:** A ranked list of technical skills based on their frequency in job postings.

### 2. Top Paying Skills

**Objective:** Identify technical skills associated with the highest average annual salaries.

**SQL concepts applied:**
- Multiple table joins
- MEDIAN()
- ROUND()
- GROUP BY
- ORDER BY
- HAVING
- NULL filtering

**Expected outcome:** A comparison of skills based on salary potential and job demand.

### 3. Optimal Skills Analysis

**Objective:** Identify skills that offer a strong combination of market demand and salary potential.

**SQL concepts applied:**
- Aggregations
- Mathematical functions (LN)
- Calculated metrics
- Filtering aggregated results
- Multi-table joins

**Expected outcome:** A prioritized list of technical skills based on their demand and salary potential.

## Key Takeaways

The analysis highlights several important trends in the data engineering job market:

- **SQL and Python:** Fundamental programming and querying skills for data engineering roles.
- **Cloud Platforms:** AWS and Azure are important technologies in modern data infrastructure.
- **Big Data Technologies:** Apache Spark is a valuable skill for processing large-scale datasets.
- **Infrastructure Tools:** Docker, Kubernetes, and Terraform are relevant to modern data engineering environments.
- **Skill Prioritization:** Combining job demand with salary information provides a more practical way to prioritize technical skills.

## SQL Skills Demonstrated

Through this project, I practiced and applied:

- Relational database concepts
- Multi-table JOIN operations
- Aggregate functions such as COUNT(), AVG(), and MEDIAN()
- GROUP BY and HAVING clauses
- WHERE conditions and NULL handling
- Sorting and limiting query results
- Mathematical functions and calculated metrics
- Analytical SQL query development

## Project Structure

```text
Data_Engineer_Job_Market_Analysis/
│
├── 01_top_demanded_skills.sql
├── 02_top_paying_skills.sql
├── 03_optimal_skills.sql
│
└── README.md
```

## What I Learned

This project helped me improve my understanding of SQL beyond basic querying.

I gained practical experience working with relational data, joining multiple tables, applying aggregations, and translating business questions into analytical SQL queries.

It also helped me understand how real-world job market data can be used to identify industry trends and make more informed decisions about technical skill development.
