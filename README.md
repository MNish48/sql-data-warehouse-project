# Data Warehouse & Analytics Project (SQL Server)

I built an end-to-end data warehouse in SQL Server. It brings together sales data from two source systems, a CRM and an ERP, into a star schema that's ready for analytics. I then used SQL to analyze customers, products and sales trends.

> Built by following the [Data With Baraa SQL Data Warehouse course](https://github.com/DataWithBaraa/sql-data-warehouse-project). The implementation, testing and notes in this repo are my own.

## 🏗️ Architecture

I used a Medallion architecture.
[ARCHITECTURE IMAGE: keep your original image line here, 02_docs/data_architecture.png]

- **Bronze:** I bulk-load the raw CSVs as they are, using a stored procedure.
- **Silver:** I clean, standardize and normalize the data, then integrate the CRM and ERP records.
- **Gold:** I build business-ready views modeled as a star schema, with fact and dimension tables.

## 📂 Repository structure

```
sql-data-warehouse-project/
├── 00_setup/               the setup guide, and the one-click Docker start for Mac
├── 01_datasets/            the six source files the project loads
│   ├── source_crm/         three files from the CRM system
│   └── source_erp/         three files from the ERP system
├── 02_docs/                the requirements, the diagrams and the notes
├── 03_scripts/             the project scripts, in the order of the videos
│   ├── init_database.sql   creates the database: run it first
│   ├── bronze/             loads the raw files
│   ├── silver/             cleans and prepares the data
│   └── gold/               builds the tables for analysis
└── 04_tests/               checks the quality of the silver and gold data
```

## 🔧 What I did

- Designed the layered architecture and drew the diagrams in draw.io
- Wrote the ETL stored procedures for bronze and silver, with load timing and error handling
- Fixed data quality issues: duplicates, nulls, invalid dates, inconsistent codes, and mismatched sales/price values
- Modeled the gold layer: dim_customers, dim_products, fact_sales
- Wrote quality tests for keys, referential integrity and business rules
- Wrote analytical SQL for customer behavior, product performance and sales trends

## 💡 What I learned

(Write 3–4 specific points: a bug you hit, a design choice you'd change, something that surprised you.)

## ▶️ How to run

1. Install SQL Server and SSMS.
2. Run 03_scripts/init_database.sql.
3. Update the CSV paths in 03_scripts/bronze/proc_load_bronze.sql, then run the bronze, silver and gold scripts in that order.
4. Run the checks in 04_tests/.

## 🛠️ Tools

SQL Server · SSMS · T-SQL · draw.io · Git/GitHub · Notion

## 🤝 Connect

[LinkedIn](https://www.linkedin.com/in/nishantmendhe48/)

## 🛡️ License

MIT. The original project is © Data With Baraa.

## 🌟 About me

Hi, I'm Nishant Mendhe, a Master of Data Science graduate from Monash University, focused on data engineering and analytics. I built this project to get hands-on with SQL Server, ETL pipelines and dimensional modeling. I'm currently looking for data engineering and data analyst roles.
