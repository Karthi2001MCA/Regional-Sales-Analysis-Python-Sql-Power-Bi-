Regional Sales Analysis – Data Analytics Project
Overview

This project analyzes 5 years of regional sales data to identify trends, profitability, and growth opportunities. The goal is to help businesses make data-driven decisions by understanding sales performance across products, regions, customers, and channels.

The project includes data cleaning, exploratory data analysis (EDA), SQL analysis, and an interactive Power BI dashboard.

Objectives

Analyze regional sales performance

Identify top products, customers, and channels

Detect seasonal sales patterns

Evaluate profit margins and revenue drivers

Build an interactive Power BI dashboard

Dataset

The dataset contains sales, customers, products, regions, and budget information.

Key columns include:

Order details: order_number, order_date, channel

Product details: product_name, unit_price, quantity

Financials: revenue, cost, profit, profit_margin_pct

Geography: state, region

Customer information

Tools & Technologies Used

Python (Pandas, NumPy, Matplotlib, Seaborn)

SQL (MySQL / SQL Server)

Power BI

Jupyter Notebook

Excel

Project Workflow

Data Loading

Loaded dataset using Python

Data Cleaning

Removed unnecessary columns

Standardized column names

Merged multiple tables

Feature Engineering

Created profit and profit_margin_pct columns

Prepared final dataset for analysis

Exploratory Data Analysis (EDA)

Monthly sales trend analysis

Top products and customers analysis

Regional performance analysis

Profit margin analysis

SQL Analysis

Wrote queries to extract key business insights

Dashboard Creation

Built interactive dashboard using Power BI

Visualized revenue, profit, and regional performance

Key Insights

Strong seasonal pattern with peak sales in May–June

Products 25 and 26 generate the highest revenue

Wholesale channel contributes the most sales

Export channel provides higher profit margins

California is the top-performing state

Revenue is concentrated among top customers

Dashboard Features

Revenue and profit overview

Sales by region and state

Customer segmentation

Product performance analysis

Channel performance

Project Structure
Regional-Sales-Analysis/
│
├── dataset/
├── notebooks/
├── sql/
├── powerbi/
├── report/
├── presentation/
└── README.md

How to Run

1-Clone the repository

git clone https://github.com/Karthi2001MCA/regional-sales-analysis.git


2-Open Jupyter Notebook

jupyter notebook


3-Run Python scripts for analysis

4-Open Power BI file to view dashboard
