# Banking & Loan Portfolio Analysis Using SQL

## Project Overview
This project focuses on analyzing a financial loan portfolio using MySQL. It uses a relational database containing customer loan information and EMI payment records to explore loan distribution, repayment performance, customer financial profiles, and credit risk indicators.

The project demonstrates practical SQL skills through database design, data retrieval, multi-table joins, aggregations, subqueries, and window functions.

## Database Structure
The project consists of two primary tables:

- **loan_details:** Contains customer demographics, loan amounts, interest rates, employment details, credit scores, loan status, and collateral information.
- **emi_information:** Contains EMI schedules, payment status, principal and interest components, late fees, bounced payments, and outstanding balances.

## SQL Concepts & Techniques
- Database and table creation
- Primary and foreign key constraints
- SELECT, WHERE, ORDER BY and LIMIT
- GROUP BY and HAVING
- Aggregate functions: COUNT, SUM, AVG, MIN and MAX
- Conditional logic using CASE
- INNER JOIN and multi-table analysis
- Subqueries
- Window functions including LAG
- Date and string functions
- Financial calculations and percentage analysis

## Business Analysis Areas
- Loan portfolio distribution and status analysis
- Customer credit score and income analysis
- Bank-wise loan distribution
- EMI collection efficiency
- Payment delays and EMI bounce patterns
- Loan default indicators
- Interest, processing fee and penalty analysis
- Customer repayment behaviour

## Tools & Technologies
- MySQL
- MySQL Workbench
- SQL

## How to Run
1. Install MySQL Server and MySQL Workbench.
2. Clone or download this repository.
3. Open the SQL scripts in MySQL Workbench.
4. Execute the database schema script first.
5. Import the sample data, if provided.
6. Execute the analytical queries.

**Note:** Review the setup script before executing it. It contains a database drop statement that may delete an existing database with the same name.

## Project Objective
To strengthen practical SQL skills and demonstrate how relational financial data can be queried and analyzed to identify loan portfolio trends, repayment patterns, and potential credit risk indicators.

---

**Author:** Your Name  
**Domain:** Data Analytics  
**Database:** MySQL
