# financial-transactions-summary-tool-grp1
This tool will process financial dataset to produce simple and meaningful summaries and/or insights.

## Team Liftoff Summary
With a Team Liftoff Meeting that emphasized alignment, cooperation, and mission clarity, our team formally began the project. To make sure that everyone knew their roles and how their contributions would fit into the broader solution, we started by going over the project scope and individual user stories. We jointly developed a Team Charter to direct our work with a common dedication to timely and high-quality delivery. Highlights of the Team Charter:

# Mission
Build a modular, reusable Python tool that summarizes financial transactions and supports future visualization or dashboard integration.
Vision
Deliver a clean, collaborative codebase that reflects Agile values—transparency, adaptability, and shared ownership.

# Success Priorities
•	Functional Python code that reads, cleans, and summarizes the dataset.
•	Clear modular functions with docstrings and testable outputs.
•	Active collaboration using GitHub (commits, issues, pull requests) and Taiga (user stories, tasks).
•	Completion of sprint goals within one week.

# Working Agreements
•	Code runs without errors and passes basic tests.
•	Functions are documented and reusable.
•	Dataset is processed and summarized meaningfully.
•	GitHub repo includes README, code, and final report.
•	Taiga board reflects completed user stories and tasks.

# Definition of Done
•	Code runs without errors and passes basic tests.
•	Functions are documented and reusable.
•	Dataset is processed and summarized meaningfully.
•	GitHub repo includes README, code, and final report.
•	Taiga board reflects completed user stories and tasks.

This liftoff session helped us build trust, clarify expectations, and establish a strong foundation for a productive sprint. With clear roles and shared goals, we are confident in our ability to deliver a high-quality project.

# Sprint Planning

# Sprint Goal
    Design and implement a modular Python tool that reads, cleans, and summarizes financial transaction data to produce actionable insights, while demonstrating Agile collaboration and traceability.

==============================================

Story #1: As a developer, I want to load and inspect the dataset so that I can understand its structure and quality.

Acceptance Criteria: 
•	Dataset loads without error. 
•	Basic summary stats printed (row count, column types, nulls). 
•	Sample rows displayed.

Story Points: 2

Assigned To: Sarmila Mahatara

Priority: High

======

Story #2: As a user, I want to clean the dataset so that summaries are accurate and consistent.

Acceptance Criteria: 
•	Missing values handled. 
•	Miss Dates parsed correctly.
•	Amounts converted to numeric. 
•	Sample rows displayed.
•	Types standardized

Story Points: 3

Assigned To: Namarshi Palit

Priority: High

======

Story #3: As a financial manager, I want monthly income vs expense summaries so that I can see trends over time.

Acceptance Criteria: 
•	The system must group all transactions by year and month.
•	Each month must show totals for credit, debit, and transfer.
•	Missing transaction types in a month must appear as 0.
•	Monthly totals must correctly calculate credit, debit and transfer.
•	Output must contain columns: year_month, credit, debit, and transfer.

Story Points: 6

Assigned To: Khawar Malik

Priority: High

======

Story #4: As a financial manager, I want a summary of total credits, debits, and transfers per customer so that I can understand each customer’s activity.

Acceptance Criteria: 
•	Each customer must show totals for credit, debit, and transfer.

Story Points: 5

Assigned To: Gustavo Noleto

Priority: Medium

======

Story #5: As a developer, I want to document all functions so that others can reuse them easily.

Acceptance Criteria: 
•	Each function has a docstring. 
•	README updated with usage examples.
•	Code is modular and readable.

Story Points: 2

Assigned To: Namarshi Palit

Priority: Medium

==============================================

