# Credit Card Financial Power BI Dashboard

## Goal
Monitor weekly credit card performance (revenue, transactions, credit
utilization and delinquency) and show how it varies by card category and
customer group.

## Dataset
- Source: Credit card financial data provided by Rishabh Mishra:
  https://github.com/rishabhnmishra/Credit_Card_Financial_Dashboard
- Structure: Two tables loaded into a PostgreSQL database and linked
  by `Client_Num`:
  - `cc_detail`: card and transaction data (card category, credit limit,
    revolving balance, transaction amount and count, utilization ratio,
    interest earned, delinquency, weekly date fields)
  - `cust_detail`: customer data (age, gender, education, marital status,
    state, job, income, satisfaction score, and car, house and loan ownership)
- Database setup: See [`create_tables.sql`](create_tables.sql) for the
  PostgreSQL table definitions.

## Tools
Power BI, DAX, PostgreSQL

## What I Did
1. Created the two tables in PostgreSQL and loaded the data
2. Connected Power BI to the database and cleaned the data in Power Query
3. Wrote DAX measures for the key metrics
4. Designed an interactive dashboard with weekly trends and filters
   
## Dashboard
- [Customer Dashboard (PDF)](Credit_card_customer_dashboard.pdf)
- [Transaction Dashboard (PDF)](Credit_card_transaction_dashboard.pdf)
- [DAX Queries (PDF)](DAX%20Queries.pdf)
  
## Acknowledgement
This project was built while following the tutorial
"POWER BI Full PROJECT for Data Analysis" by Rishabh Mishra
(https://www.youtube.com/watch?v=8XoDVwWdaqI). The dataset is from the
tutorial. I recreated the database setup, DAX measures and dashboard myself
to practice the end-to-end workflow.
