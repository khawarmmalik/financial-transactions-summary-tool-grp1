# Financial Transactions Summary Tool – Group 1

This repository contains our group project for "Assignment 2: Financial Transactions Summary Tool" in the Agile Software Development course.

The goal of this project is to build a modular, reusable Python tool that processes a financial transactions dataset and produces simple, meaningful summaries that could later be used in dashboards or other analytics tools.

## Sprint Goal

In one sprint, deliver a working Python tool that:
- Reads the instructor-provided financial transactions CSV file,
- Cleans and standardizes the data (dates, amounts, transaction types, descriptions)
- Produces monthly and customer-level summaries for credit, debit, and transfer transactions
- Generates simple visualizations that stakeholders can easily understand,
- Is developed collaboratively using Agile practices (user stories, branches, PRs, reviews).

## Features

- Data loading
  - "load_transactions(file_path)" loads the raw CSV file and prints basic metadata.

- Data cleaning
  - "clean_transactions(df)" standardizes column names, converts data types, removes duplicates, and prepares the dataset for analysis.

- Monthly summaries
  - "summarize_monthly(df)" creates a table of total credit, debit, and transfer amounts per month ('year_month').
  - "plot_monthly_summary(monthly_df)" visualizes monthly trends using three subplots (credit, debit, transfer).

- Customer-level summaries
  - "summarize_by_customer(df)" aggregates total credit, debit, and transfer per 'customer_id'.
  - "plot_top5_customer_subplots(customer_summary_df)" shows the Top 5 customers by debit, credit, and transfer in three horizontal bar charts.

All core logic is implemented as reusable functions so that the outputs can be integrated later into dashboards.


## Repository Structure

- FINANCIAL-TRANSACTIONS-SUMMARY-TOOL-GRP1/
- ├── data/
- │   └── financial_transactions.csv      # Instructor dataset (not tracked in git)
- ├── docs/
- │   ├── Assignment 2 - grp_1.docx
- │   └── Assignment 2 Financial Transactions Summary Tool.pdf
- ├── src/
- │   ├── __init__.py
- │   └── summary_tool.ipynb              # Main notebook with functions + main() pipeline
- ├── .gitignore
- ├── README.md
- └── requirements.txt

###  ----------------------------- End of File ----------------------------- ###
