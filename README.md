# 🦠 COVID-19 Analytics Pipeline — PySpark Data Engineering Project

> An end-to-end data analytics pipeline built using **PySpark** to analyze global COVID-19 trends from multiple real-world datasets.  
The project focuses on data ingestion, cleaning, transformation, aggregation, joins, window functions, feature engineering, and visualization-ready output generation.

---

# 📋 Table of Contents

- [Project Overview](#project-overview)
- [Business Problem Statement](#business-problem-statement)
- [Core Features](#core-features)
- [Datasets Used](#datasets-used)
- [Module-wise Tasks](#module-wise-tasks)
- [Pipeline Architecture](#pipeline-architecture)
- [Analytics Outputs](#analytics-outputs)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Visualization Scope](#visualization-scope)
- [Deliverables](#deliverables)
- [Educational Goals](#educational-goals)
- [Future Enhancements](#future-enhancements)
- [License](#license)

---

# 📌 Project Overview

The **COVID-19 Analytics Pipeline** is a PySpark-based data engineering and analytics project designed to process multiple COVID-19 datasets and generate meaningful insights from raw pandemic data.

The project uses several real-world CSV datasets containing:

- Daily confirmed cases
- Deaths
- Recoveries
- Active cases
- Country-wise statistics
- WHO region data
- Population details
- US county-level information
- Latitude and longitude-based geographic data

The main objective is to build a scalable analytics workflow that converts raw COVID-19 data into clean, structured, and visualization-ready datasets.

This project simulates how a real-world analytics team processes pandemic data for reporting, monitoring, and decision-making.

---

# 🌍 Business Problem Statement

During the COVID-19 pandemic, governments, healthcare organizations, and analysts needed quick and reliable answers to important questions such as:

- Which countries were most affected?
- Which WHO regions had the highest recovery rates?
- When did global cases peak?
- Which countries had high active case burdens?
- How did population size impact infection rates?
- Which regions showed faster recovery?
- Which countries had the highest death rate?

The challenge is that COVID-19 data is spread across multiple datasets with different formats, column names, granularity levels, and missing values.

This project solves that problem by creating a robust PySpark pipeline that can ingest, clean, transform, join, analyze, and export COVID-19 analytics data efficiently.

---

# ✨ Core Features

| Module | Features |
|---|---|
| 📥 Data Ingestion | Load multiple CSV datasets into PySpark DataFrames |
| 🧾 Schema Handling | Infer schema, print schema, validate row counts |
| 🧹 Data Cleaning | Handle null values, duplicates, inconsistent country names |
| 🌍 Country Standardization | Normalize naming differences like US/USA |
| 📊 Aggregations | Generate country-wise and region-wise KPIs |
| ⏱️ Time-Series Analysis | Analyze daily and monthly COVID trends |
| 🪟 Window Functions | Use lag, dense_rank, partition-based analytics |
| 🔗 Joins | Compare datasets and enrich data |
| 🧭 Geographic Analysis | Analyze state-wise and geo-coordinate case patterns |
| 🧠 Feature Engineering | Create severity categories and infection rates |
| 📤 Export Layer | Save outputs as CSV and Parquet |
| 📈 Visualization Ready | Prepare datasets for Matplotlib, Plotly, Tableau, Power BI |

---

# 📂 Datasets Used

Dataset source:

```text
https://www.kaggle.com/datasets/imdevskp/corona-virus-report
```

| Dataset | Description |
|---|---|
| `full_grouped.csv` | Daily country-level COVID trends |
| `covid_19_clean_complete.csv` | Location-level historical COVID data |
| `country_wise_latest.csv` | Latest country-wise statistics |
| `day_wise.csv` | Global day-wise COVID trends |
| `usa_county_wise.csv` | US county-level COVID data |
| `worldometer_data.csv` | Population and global COVID statistics |

---

# 🧩 Module-wise Tasks

---

# 📥 Module 1 — Data Loading & Schema Handling

## Task 1 — Load All CSV Files into PySpark DataFrames

## Objective

Load all COVID datasets into Spark DataFrames and inspect their schema.

## Requirements

- Load all CSV files
- Use header support
- Infer schema
- Print schema
- Count rows

## Concepts Practiced

```python
spark.read.csv()
inferSchema
printSchema()
count()
```

## Input Files

```text
full_grouped.csv
covid_19_clean_complete.csv
country_wise_latest.csv
day_wise.csv
usa_county_wise.csv
worldometer_data.csv
```

## Output

```text
Schema and row count summary for every dataset
```

---

# 🧹 Module 2 — Data Cleaning Tasks

---

## Task 2 — Handle Missing Province/State Values

## Objective

Find and handle missing `Province/State` values in `covid_19_clean_complete.csv`.

## Requirements

- Find rows where `Province/State` is null
- Replace null values with `"Unknown"`
- Generate country-wise null count report

## Concepts Practiced

```python
isNull()
fillna()
filter()
groupBy()
count()
```

## Output

```text
Country-wise missing Province/State report
```

---

## Task 3 — Standardize Country Names

## Objective

Standardize inconsistent country names across datasets.

## Example Issues

```text
US → USA
Korea, South → South Korea
Taiwan* → Taiwan
```

## Requirements

- Check country name differences
- Apply standard naming
- Ensure consistency before joins

## Concepts Practiced

```python
when()
regexp_replace()
withColumn()
```

---

## Task 4 — Remove Duplicate Daily Records

## Objective

Remove duplicate records based on country and date.

## Requirements

- Check duplicates using `Country + Date`
- Remove duplicate daily records

## Concepts Practiced

```python
dropDuplicates()
```

---

# 📊 Module 3 — Aggregation Tasks

---

## Task 5 — Top 10 Countries by Total Confirmed Cases

## Dataset

```text
country_wise_latest.csv
```

## Objective

Find countries with highest confirmed cases.

## Output

| Country | Confirmed |
|---|---|

## Concepts Practiced

```python
orderBy()
limit()
```

## Visualization

```text
Bar chart
```

---

## Task 6 — Top 10 Countries by Death Rate

## Objective

Calculate death rate and find highest-risk countries.

## Formula

```text
Death Rate = (Deaths / Confirmed) * 100
```

## Visualization

```text
Horizontal bar chart
```

---

## Task 7 — WHO Region-wise Total Cases

## Objective

Generate WHO region-wise COVID summary.

## Metrics

- Total confirmed
- Total deaths
- Total recovered

## Concepts Practiced

```python
groupBy()
agg()
sum()
```

## Visualization

```text
Pie chart / stacked bar chart
```

---

# ⏱️ Module 4 — Time-Series Analysis

---

## Task 8 — Daily Global New Cases Trend

## Dataset

```text
day_wise.csv
```

## Objective

Analyze global daily new cases trend.

## Output Columns

```text
Date
New cases
```

## Visualization

```text
Line chart
```

---

## Task 9 — Daily Global Death Growth Trend

## Objective

Calculate daily death growth percentage.

## Formula

```text
Daily Death Growth % = (New deaths / Previous Day Deaths) * 100
```

## Concepts Practiced

```python
Window
lag()
```

## Visualization

```text
Line chart
```

---

## Task 10 — Monthly COVID Case Growth

## Dataset

```text
full_grouped.csv
```

## Objective

Extract monthly confirmed case trends.

## Concepts Practiced

```python
month()
groupBy()
sum()
```

## Visualization

```text
Monthly trend chart
```

---

# 🪟 Module 5 — Window Function Tasks

---

## Task 11 — Top 5 Most Affected Countries Per WHO Region

## Dataset

```text
country_wise_latest.csv
```

## Objective

Rank countries within each WHO region based on confirmed cases.

## Concepts Practiced

```python
Window.partitionBy()
dense_rank()
```

## Visualization

```text
Grouped bar chart
```

---

## Task 12 — Country-wise Daily Case Increase

## Dataset

```text
full_grouped.csv
```

## Objective

Calculate daily increase per country.

## Formula

```text
Daily Increase = Today Confirmed - Yesterday Confirmed
```

## Concepts Practiced

```python
lag()
Window.partitionBy()
orderBy()
```

## Visualization

```text
Country trend chart
```

---

# 🔗 Module 6 — Join Operations

---

## Task 13 — Compare Latest Dataset Sources

## Datasets Joined

```text
country_wise_latest.csv
worldometer_data.csv
```

## Objective

Compare confirmed cases, deaths, and recoveries from two sources.

## Join Key

```text
Country/Region
```

## Output

```text
Countries with large mismatches between datasets
```

## Concepts Practiced

```python
join()
withColumn()
calculated columns
```

---

## Task 14 — Population vs Total Cases

## Dataset

```text
worldometer_data.csv
```

## Objective

Calculate infection rate using population data.

## Formula

```text
Infection Rate = (Total Cases / Population) * 100
```

## Output

```text
Top countries with highest infection rate
```

## Visualization

```text
Scatter plot / bar chart
```

---

# 🧭 Module 7 — Geographic Analysis

---

## Task 15 — USA State-wise Case Distribution

## Dataset

```text
usa_county_wise.csv
```

## Objective

Find number of counties reported per state.

## Grouping Column

```text
Province_State
```

## Visualization

```text
US map / bar chart
```

---

## Task 16 — Latitude-Longitude Based Case Clusters

## Dataset

```text
covid_19_clean_complete.csv
```

## Objective

Create geo dataset using latitude, longitude, and confirmed cases.

## Output Columns

```text
Lat
Long
Confirmed
```

## Visualization

```text
Geo scatter plot
```

---

# 🧠 Module 8 — Advanced Analytical Tasks

---

## Task 17 — Recovery Rate Analysis

## Dataset

```text
country_wise_latest.csv
```

## Formula

```text
Recovery Rate = (Recovered / Confirmed) * 100
```

## Objective

Find best and worst recovery countries.

## Visualization

```text
Bar chart
```

---

## Task 18 — Active Case Burden Analysis

## Objective

Find countries where active cases are greater than recovered cases.

## Condition

```text
Active Cases > Recovered Cases
```

## Output

```text
High-risk countries list
```

---

## Task 19 — Identify Pandemic Peaks

## Dataset

```text
day_wise.csv
```

## Objective

Find dates where:

- New cases were maximum
- New deaths were maximum

## Visualization

```text
Peak markers on line chart
```

---

# 🧬 Module 9 — Feature Engineering

---

## Task 20 — Create Severity Category

## Objective

Create severity labels based on confirmed cases.

## Severity Rules

| Category | Confirmed Cases |
|---|---|
| Low | `< 10K` |
| Medium | `10K – 100K` |
| High | `100K – 1M` |
| Critical | `> 1M` |

## Concepts Practiced

```python
when()
otherwise()
withColumn()
```

## Visualization

```text
Pie chart
```

---

# 🏗️ Module 10 — Final Mini Pipeline Project

---

## Task 21 — Build COVID Analytics Pipeline

## Objective

Build a complete end-to-end PySpark analytics pipeline.

## Pipeline Steps

```text
Step 1: Extract all datasets
Step 2: Clean missing values
Step 3: Standardize columns and country names
Step 4: Join datasets
Step 5: Generate analytics tables
Step 6: Store outputs as CSV and Parquet
Step 7: Use output for visualization dashboard
```

## Analytics Tables Generated

| Output Table | Purpose |
|---|---|
| `top_countries` | Most affected countries |
| `region_summary` | WHO region summary |
| `daily_trends` | Global daily trend |
| `mortality_report` | Death-rate analytics |
| `recovery_report` | Recovery-rate analytics |
| `infection_rate_report` | Population-based infection rate |
| `severity_report` | Severity category classification |

---

# 🏛️ Pipeline Architecture

```text
Raw CSV Datasets
        ↓
PySpark Data Ingestion
        ↓
Schema Validation
        ↓
Data Cleaning
        ↓
Country Name Standardization
        ↓
Deduplication
        ↓
Aggregation & KPIs
        ↓
Window Function Analysis
        ↓
Dataset Joins
        ↓
Feature Engineering
        ↓
Export as CSV / Parquet
        ↓
Visualization Dashboard
```

---

# 📤 Analytics Outputs

```text
output/
├── cleaned/
│   ├── cleaned_full_grouped.parquet
│   ├── cleaned_country_wise_latest.parquet
│   └── cleaned_worldometer.parquet
│
├── analytics/
│   ├── top_10_countries.csv
│   ├── death_rate_report.csv
│   ├── who_region_summary.csv
│   ├── daily_global_trends.csv
│   ├── monthly_case_growth.csv
│   ├── recovery_rate_report.csv
│   ├── active_case_burden.csv
│   └── severity_category_report.csv
│
└── visualizations/
    ├── top_countries_bar_chart.png
    ├── death_rate_horizontal_bar.png
    ├── daily_cases_line_chart.png
    ├── monthly_growth_chart.png
    └── recovery_rate_chart.png
```

---

# 📁 Project Structure

```text
covid19-pyspark-analytics/
│
├── data/
│   ├── full_grouped.csv
│   ├── covid_19_clean_complete.csv
│   ├── country_wise_latest.csv
│   ├── day_wise.csv
│   ├── usa_county_wise.csv
│   └── worldometer_data.csv
│
├── notebooks/
│   └── covid_analysis.ipynb
│
├── src/
│   ├── main.py
│   ├── ingestion.py
│   ├── cleaning.py
│   ├── transformations.py
│   ├── aggregations.py
│   ├── window_analysis.py
│   ├── joins.py
│   ├── feature_engineering.py
│   └── visualization.py
│
├── output/
│   ├── cleaned/
│   ├── analytics/
│   └── visualizations/
│
├── reports/
│   └── final_insights_report.md
│
├── requirements.txt
└── README.md
```

---

# 💻 Tech Stack

| Technology | Purpose |
|---|---|
| PySpark | Large-scale distributed data processing |
| Python | Scripting and pipeline orchestration |
| Spark SQL | SQL-style analytical queries |
| CSV | Raw dataset format |
| Parquet | Optimized processed output storage |
| Matplotlib | Static visualizations |
| Plotly | Interactive visualizations |
| Power BI / Tableau | Dashboard creation |

---

# 🚀 Getting Started

---

## Prerequisites

```bash
Python 3.9+
Apache Spark
PySpark
Jupyter Notebook
```

---

## Install Dependencies

```bash
pip install pyspark pandas matplotlib plotly
```

---

## Download Dataset

Download the dataset from Kaggle:

```text
https://www.kaggle.com/datasets/imdevskp/corona-virus-report
```

Place all CSV files inside the `data/` folder.

---

## Run PySpark Script

```bash
python src/main.py
```

---

## Run Notebook

```bash
jupyter notebook notebooks/covid_analysis.ipynb
```

---

# 📈 Visualization Scope

| Task | Visualization |
|---|---|
| Top 10 Confirmed Cases | Bar chart |
| Death Rate | Horizontal bar chart |
| WHO Region Summary | Pie chart / stacked bar |
| Daily New Cases | Line chart |
| Daily Death Growth | Line chart |
| Monthly Growth | Monthly trend chart |
| Top Countries per Region | Grouped bar chart |
| Infection Rate | Scatter plot / bar chart |
| USA State Distribution | Map / bar chart |
| Geo Clusters | Geo scatter plot |
| Recovery Rate | Bar chart |
| Pandemic Peaks | Line chart with markers |
| Severity Category | Pie chart |

---

# 📦 Deliverables

| Deliverable | Description |
|---|---|
| PySpark Scripts / Notebook | Ingestion, cleaning, analytics |
| Cleaned Datasets | Standardized and deduplicated outputs |
| Aggregated Datasets | KPI and analytics tables |
| Visualizations | Charts using Matplotlib / Plotly / BI tools |
| Final Report | Business insights and observations |
| Dashboard-Ready Files | CSV / Parquet files for visualization tools |

---

# 📊 Key Business Questions Answered

- Which country had the highest confirmed cases?
- Which country had the highest death rate?
- Which WHO region had the most cases?
- Which WHO region recovered fastest?
- When did global cases peak?
- Which countries had the highest infection rate?
- Which countries had active cases greater than recovered cases?
- Which countries handled recovery well?
- How did cases grow month by month?

---

# 🎯 Educational Goals

| Module | Learning Outcome |
|---|---|
| Data Loading | Read multiple CSV files in PySpark |
| Schema Handling | Infer and inspect schemas |
| Data Cleaning | Null handling, duplicate removal |
| Data Standardization | Country name normalization |
| Aggregation | groupBy, agg, orderBy |
| Time-Series Analysis | Date-based trend analysis |
| Window Functions | lag, dense_rank, partitionBy |
| Joins | Multi-dataset comparison |
| Feature Engineering | Severity categories, infection rate |
| Exporting | Save as CSV and Parquet |
| Visualization | Dashboard-ready analytics |

---

# 🔮 Future Enhancements

- Airflow-based pipeline scheduling
- Delta Lake integration
- Real-time COVID data ingestion
- Databricks implementation
- Power BI dashboard
- Tableau dashboard
- ML-based case forecasting
- Automated anomaly detection
- Cloud deployment on AWS EMR or Dataproc
- Data quality checks using Great Expectations

---

# 📜 License

This project is created for educational and learning purposes.  
The dataset is sourced from Kaggle and subject to its respective license.

---

> 🦠 *"Raw data becomes powerful only when it is cleaned, structured, analyzed, and transformed into decisions."*
