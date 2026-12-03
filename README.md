# Adventure Works Executive Dashboard: Sales, Product & Customer Analysis

An interactive 4-page Power BI dashboard analysing Adventure Works sales performance across products, customers and territories for 2015-2017.

## Dashboard Preview

### 1. Overview
![Overview]

### 2. Sales
![Sales]

### 3. Product
![Product]

### 4. Customer
![Customer]

## Tools Used
Power BI, DAX, Power Query, Data Modeling

## Data Model
The model has 9 related tables:

| Table | Purpose |
|-------|---------|
| AW_Sales | Sales transactions (fact table) |
| AW_Returns | Returned products |
| AW_Customers | Customer details and demographics |
| AW_Products | Product details, price and cost |
| AW_Categories | Product categories |
| AW_Subcategories | Product subcategories |
| AW_Territories | Region and country |
| AW_Calendar | Date table for time analysis |
| Measure and parameter tables | Measures, Top N |

## Dashboard Pages
- **Overview:** Headline KPIs (Total Sales, Total Profit, Total Orders, Average Order Value, Units Returned), yearly performance, monthly revenue and profit trend, revenue by region, country and category, and top 10 products.
- **Sales:** Revenue trend, seasonality (month by month, year over year), category revenue by year, revenue by territory and the top 200 orders.
- **Product:** Revenue by category and subcategory, top 15 products, profit margin, highest return-rate products, returns by category and price vs. cost.
- **Customer:** Revenue by age group, income, occupation, education, gender and marital status, repeat customer %, and the top 20 customers.

## Key Features
- Slicers for year, region and category
- Page navigation buttons
- Dynamic Top N 
- DAX measures for Total Sales, Total Profit, Profit Margin %, Average Order Value, Return Loss %, Repeat Customers 

## How to Open the Project
1. Download `AdventureWorks_Dashboard.pbix` from this repository.
2. Open it in Power BI Desktop (free from Microsoft).

## Author
Rahul Roy 
