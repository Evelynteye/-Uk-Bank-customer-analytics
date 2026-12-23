# UK Banking Customer Analytics Dashboard

## Business Problem
A UK bank wanted to understand who its customers are, where they are, and who holds the most money — so they can target the right customers with the right products.

## Dataset
UK Banking Customer Dataset — 4,014 customers
Columns: Customer ID, Age, Gender, Region, Occupation, Balance

## Tools Used
Excel | Power Query | Power BI | DAX

## Data Cleaning — Done in Power Query
1. Loaded data with Data → From Table/Range
2. Removed Duplicates — to remove customers counted twice
3. Trim & Clean — removed extra spaces in Gender, Region, Occupation
4. Standardized Text — Capitalize Each Word, so Male / MALE / male all became Male
5. Replace Values — M → Male, F → Female, Eng → England, NI → Northern Ireland
6. Fixed Data Types — Age to Whole Number, Balance to Currency
7. Removed Errors & Blanks — removed invalid ages and blank rows
8. Loaded back as Cleaned_Data table

## What I Built
1. KPIs: Total Balance (£159.6M), Customer Count (4,014), Average Age (39)
2. Segmentation by Gender, Age, Occupation, Region, and Balance
3. Visuals: Map, Treemap, Bar Charts, Balance Distribution

## Key Insights
1. Total Balance: £159.6M from 4,014 customers, Average Age 39
2. Core Customer: 30-40 years old = 39.8% of all customers
3. Occupation: White Collar = 1,955 customers (48.7%) — highest value group
4. Region: Wales has the highest Average Balance (£42.39K), higher than England (£39.29K)
5. Balance: Most customers hold £0-£25K — huge opportunity for savings / upsell products

## Recommendation
Focus marketing on White Collar customers aged 30-40 in Wales & Scotland, and create a savings product to move low-balance customers (£0-25K) to higher balances.

## Files in this Repo
- dashboard.png — Final dashboard screenshot
- UK_Bank_Customer_Data_Cleaned.xlsx — Cleaned data from Power Query
- UK_Bank_Dashboard.pbix — Power BI dashboard file
