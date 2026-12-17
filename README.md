# SQL_Module_End_Assignment
E-Commerce Customer Churn Analysis

## Project Overview
This project focuses on analyzing an e-commerce customer dataset to understand customer behavior, identify churn patterns, and explore factors that may influence customer retention.

The project uses **MySQL** to perform data cleaning, data transformation, exploratory data analysis, and customer returns analysis.

## Objectives
- Clean and prepare the customer dataset for analysis.
- Handle missing values and inconsistent data.
- Identify and manage outliers.
- Perform exploratory data analysis using SQL queries.
- Analyze customer churn, complaints, purchasing behavior, and satisfaction.
- Combine customer and returns data using SQL joins.

## Tools and Technologies
- **Database:** MySQL
- **SQL Environment:** MySQL Workbench

## Dataset Description
The project uses an e-commerce customer dataset containing information about:
- Customer demographics
- Customer tenure
- Preferred login devices
- Preferred order categories
- Preferred payment methods
- Shopping behavior
- Cashback and order details
- Customer complaints
- Customer churn status

A separate `customer_returns` table was created to store return information, including Return ID, Customer ID, Return Date, and Refund Amount.

## Tasks Performed

### 1. Data Cleaning and Preprocessing
- Identified and handled missing values using mean and mode imputation.
- Detected and removed outliers based on the given assignment criteria.
- Standardized inconsistent categorical values.
- Renamed columns to correct spelling and improve consistency.
- Created new columns: `ComplaintReceived` and `ChurnStatus`.
- Removed the original `Complain` and `Churn` columns after creating the required replacement columns.

### 2. Exploratory Data Analysis
Performed SQL-based analysis to answer business questions related to:
- Customer churn distribution.
- Average tenure and total cashback among churned customers.
- Percentage of churned customers who raised complaints.
- Churn patterns across city tiers and order categories.
- Preferred payment methods among active customers.
- Order amount hike based on customer preferences.
- Device registration and coupon usage.
- Customer satisfaction and complaint patterns.
- Preferred order categories based on average cashback.
- Warehouse distance categories and customer churn.
- Customer order behavior based on marital status and city tier.

### 3. Customer Returns Analysis
- Created a separate `customer_returns` table.
- Inserted and verified 8 customer return records.
- Used an INNER JOIN to combine customer information with return details.
- Identified customers who had churned and raised complaints.

## Key Findings
Some important findings from the analysis include:
- City Tier 1 had the highest number of customers.
- Debit Card was the most preferred payment method among active customers.
- City Tier 3 had the highest number of churned customers in the Laptop & Accessory category.
- The Others, Grocery, and Fashion categories ranked among the top three based on average cashback.

## SQL Concepts and Functions Used
- SELECT, WHERE, ORDER BY
- GROUP BY and HAVING
- Aggregate functions: COUNT(), SUM(), AVG(), MAX()
- Subqueries
- INNER JOIN
- DISTINCT and LIMIT
- UPDATE and DELETE
- ALTER TABLE and DROP COLUMN
- IF() and CASE expressions
- CREATE TABLE and INSERT INTO

## Conclusion
This project provided practical experience in using SQL for data cleaning, data transformation, exploratory data analysis, and customer behavior analysis.

It also strengthened my understanding of relational databases, aggregate functions, subqueries, and table joins while demonstrating how SQL can be used to extract meaningful insights from e-commerce data.
