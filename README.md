# SalesPerformance
An SQL code for querrying sales performance

## Learning Objectives
- upload a sales report
- use of sql to query sales
- identify best selling product using sql
- compare monthly and quarterly revenue
- identify high performing regions
- use excel and pivot chart to create dashboard

## Tools Used
| Tools | Purpose |
|-|-|
|Github|Project Hosting|
|MSSQL|Hosting DataBase and Running SQL Codes|
|Excel|Data Cleaning, Creation of Pivot Table and Dashboard|
|Author|Udosen Emmanuel|

# ANALYSIS
## Best selling product SQL code
          select  
            category, sum(profit_ngn) As Profits from sales_performance 
          group by category 
          order by Profits desc ;

## Compare monthly and quarterly revenue
(Month-on-Month and QTR  high-performing product choose 1 to 12 for Jan to dec, and qtr1 = 1,2,3|qtr2=4,5,6|qtr3=7,8,9|qtr4=10,11,12)

          select  
            product_name, sum(profit_ngn) as profit 
            from sales_performance 
          where 
            (MONTH( order_Date) in (4,5,6)) And year(order_date) in (2025)
            group by product_name order by 2 desc;

## Project Files
- Readme.me
- Raw Data File
- Cleaned Pivot Excel File




