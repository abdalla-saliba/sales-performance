# Retail Sales Performance Analysis

## Project Overview

This project analyzes retail sales data to understand business performance, identify profitable product categories, compare store performance, and uncover sales trends.

I used Excel and Power Query for data cleaning, MySQL for data exploration and analysis, and Microsoft Power BI to build an interactive dashboard.

The project follows an end-to-end data analytics workflow, from raw data preparation to business insights and recommendations.

![alt text](<project sales performace analysis for retail.png>)

## Business Problem

The business needs a clearer understanding of its sales performance to make better decisions.

Management wants to answer the following questions:

- Which products and categories generate the most revenue and profit?
- Which stores perform best?
- How does revenue change from month to month?
- Which sales channel performs better: physical stores or online?
- Which customer segment contributes the most revenue?
- How can the business improve profitability and sales performance?

## Tools and Technologies

- **Microsoft Excel:** Initial data inspection and validation.
- **Power Query:** Data cleaning, transformation, and preparation.
- **MySQL:** Data exploration, table joins, aggregation, and business analysis using SQL.
- **Microsoft Power BI:** Interactive dashboard development and visualization.
- **DAX:** Calculated measures for revenue, cost, profit, quantity sold, and profit margin.
- **GitHub:** Project documentation and portfolio presentation.

## Project Workflow

### 1. Data Cleaning and Preparation — Excel and Power Query

I inspected the raw sales data and prepared it for analysis.

The cleaning and transformation steps included:

- Identifying missing values and removing rows with missing values in required fields.
- Removing duplicate records.
- Standardizing text values using uppercase formatting.
- Converting date values into a consistent date format.
- Checking required numerical fields, including quantity and discount.
- Connecting sales data with product information to retrieve unit prices.
- Validating sales amounts against quantity, unit price, and discount.
- Preparing the cleaned data for database analysis.

The project uses four main datasets: sales, products, customers, and stores.

### 2. SQL Analysis — MySQL

I imported the datasets into MySQL and used SQL queries to answer business questions.

The analysis included:

**Overall Business Performance**
- Total revenue
- Total quantity sold
- Average transaction value

**Product Performance**
- Revenue by product
- Quantity sold by product
- Product cost and profit
- Profit margin by product

**Store Performance**
- Revenue by store
- Quantity sold by store
- Profit by store
- Comparison of store performance across cities

**Monthly Sales Trends**
- Monthly revenue
- Monthly quantity sold
- Identification of the highest- and lowest-revenue months

**Sales Channel Analysis**
- Comparison of physical-store and online sales
- Transaction counts
- Revenue and average transaction value by channel

**Customer Segment Analysis**
- Revenue by customer segment
- Number of unique customers
- Transaction counts
- Average transaction value

**Product Category Analysis**
- Revenue by category
- Estimated product costs
- Total profit by category
- Comparison of category profitability

I also resolved CSV-import column-name issues and converted text-formatted dates into valid MySQL dates so that monthly analysis would work correctly.

### 3. Power BI Dashboard

I connected the four datasets in Power BI and created relationships between sales and the product, customer, and store tables.

I created DAX measures for:

- Total Revenue
- Total Cost
- Total Profit
- Profit Margin %
- Total Quantity Sold

I then built an interactive dashboard containing:

- KPI cards for key business metrics
- Revenue by product category
- Monthly revenue trend
- Revenue by store
- Category, channel, and city slicers

The dashboard uses a dark navy background, blue charts, and contrasting KPI cards to provide a consistent business-reporting style.

## Key Findings

The following findings are based on the SQL analysis of the cleaned dataset.

### Overall Performance

- Total revenue: **220,993.79**
- Total quantity sold: **1,001 units**
- Average transaction value: **547.01**

*Currency is not specified in the dataset.*

### Product Category Performance

| Category | Revenue | Profit |
|---|---:|---:|
| Electronics | 177,745.60 | 38,640.60 |
| Furniture | 24,789.60 | 7,939.60 |
| Office Equipment | 9,504.00 | 2,689.00 |
| Accessories | 8,954.59 | 3,986.59 |

Electronics was the largest category by revenue and total profit. Accessories generated less revenue than Office Equipment but produced a higher total profit.

### Store Performance

| Store | Revenue | Profit |
|---|---:|---:|
| Mogadishu | 87,868.63 | 21,032.63 |
| Kismayo | 49,165.07 | 11,723.07 |
| Hargeisa | 48,801.00 | 11,876.00 |
| Garowe | 33,734.09 | 8,249.09 |

Mogadishu was the strongest store in both revenue and total profit. Garowe generated the lowest revenue among the four stores.

### Monthly Revenue

| Month | Revenue |
|---|---:|
| January 2025 | 45,350.80 |
| February 2025 | 23,502.73 |
| March 2025 | 41,746.52 |
| April 2025 | 43,975.47 |
| May 2025 | 40,072.98 |
| June 2025 | 26,345.29 |

January generated the highest monthly revenue, while February generated the lowest. May had the highest quantity sold, with 203 units.

### Sales Channel Performance

| Channel | Transactions | Revenue |
|---|---:|---:|
| Store | 258 | 142,981.63 |
| Online | 146 | 78,012.16 |

Physical stores contributed approximately 64.7% of total revenue, while online sales contributed approximately 35.3%.

### Customer Segment Performance

| Segment | Customers | Revenue |
|---|---:|---:|
| Consumer | 9 | 132,177.52 |
| Business | 6 | 88,816.27 |

Consumer customers generated the most revenue in this dataset. These customer counts are relatively small, so the findings should not automatically be generalized to a larger customer population.

## Business Recommendations

Based on the analysis, I recommend that management:

1. Investigate the factors contributing to Mogadishu's stronger performance and determine whether successful practices can be applied to other stores.
2. Maintain strong Electronics performance while evaluating opportunities to grow Furniture and Accessories.
3. Investigate monthly sales fluctuations and identify factors contributing to lower-revenue months.
4. Explore ways to increase online sales while maintaining the performance of physical stores.
5. Investigate the higher profit margin of Accessories compared with Office Equipment before making decisions about product investment.
6. Continue monitoring customer segments, product profitability, and store performance through an interactive dashboard.

These recommendations identify areas for further investigation; the analysis does not establish the causes of the observed differences.

## Skills Demonstrated

- Data cleaning and transformation
- Excel and Power Query
- SQL querying and aggregation
- INNER JOIN operations across multiple tables
- GROUP BY, ORDER BY, and aggregate functions
- Date conversion and monthly trend analysis
- Revenue, cost, profit, and margin calculations
- Power BI data modeling and relationships
- DAX measures
- Interactive dashboard design
- Business analysis and data-driven recommendations
- Technical documentation

## Project Deliverables

The repository is intended to contain:

- Raw and cleaned datasets
- SQL scripts and analysis queries
- Power BI dashboard file (`.pbix`)
- Dashboard screenshots
- Project documentation and business findings

## Conclusion

This project demonstrates an end-to-end approach to retail data analysis using Excel, MySQL, and Power BI.

By cleaning the data, analyzing business performance through SQL, and visualizing the findings in Power BI, I developed a reusable workflow for transforming raw sales data into insights that can support business decisions.

The project also strengthened my practical skills in data preparation, relational data analysis, DAX, visualization, and business communication.