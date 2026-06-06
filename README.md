# Data-Driven Scouting: Identifying Market Opportunities Using SQL

## 📌 Project Overview
In modern football (soccer), data has transformed how clubs recruit talent and optimize budgets. This project simulates the role of a **Club Data Analyst** tasked with finding high-performing, undervalued players ("hidden gems") using advanced SQL techniques. 

By treating a raw dataset as a production-ready relational database, this project demonstrates clean data architecture, rigorous data cleaning, and advanced analytical querying.

### 🎯 Key Objectives
* **Data Ingestion & Modeling:** Migrate raw data from CSV to a structured PostgreSQL database with optimized data types.
* **Data Cleaning & Quality Assurance:** Standardize positions, handle missing values, and filter anomalies.
* **Advanced Analytics:** Use Window Functions, CTEs, and aggregations to rank players by efficiency and uncover undervalued talent.

---

## 🛠️ Tech Stack
* **Database Engine:** PostgreSQL
* **Language:** SQL
* **Tools:** GitHub Desktop

---

## 📂 Repository Structure
```text
├── data/
│   └── players.csv          # Raw dataset from Kaggle (Ignored by Git)
├── sql_scripts/
│   └── 01_db_setup.sql      # Database & table creation
└── README.md                # Project documentation