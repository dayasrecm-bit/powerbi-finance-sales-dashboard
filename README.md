### &#x20;Sales \& Profitability Analysis Dashboard | Power BI



An end-to-end interactive Power BI dashboard built to analyze sales performance, profitability, supplier performance, customer insights, and budget variance for an electronics retail business.



This project demonstrates data modeling, DAX calculations, business intelligence reporting, and interactive dashboard design using Power BI.



\---



\#  Project Overview



This dashboard enables business users to monitor key financial and operational KPIs while exploring sales trends across products, customers, suppliers, and countries.



The project was built using a Star Schema data model with multiple dimension tables, custom DAX measures, drill-through pages, and interactive tooltips to create a dynamic reporting experience.



\---



\#  Business Objectives



The dashboard helps answer questions such as:



\- How much revenue and profit has the business generated?

\- How is actual performance compared with budget?

\- Which products generate the highest revenue and profit?

\- Which suppliers contribute the most to sales?

\- Which countries generate the highest revenue?

\- What are the company's key profitability metrics?

\- Which products and suppliers require further investigation?



\---



\#  Data Model



The dashboard follows a \*\*Star Schema\*\* data model for improved performance and simplified reporting.



\## Fact Tables



\### Sales\_Data

Contains transactional sales information including:



\- Revenue

\- Profit

\- Units Sold

\- Unit Price

\- Discount %

\- Salesperson

\- Customer

\- Product



\### Budget\_Data



Contains monthly budget information including:



\- Budget Revenue

\- Budget Profit

\- Country

\- Budget Month



\---



\## Dimension Tables



\### Product\_Data



\- Product

\- Category

\- Supplier

\- Launch Year

\- Target Margin %



\### Customer\_Data



\- Customer Name

\- Customer ID

\- Country

\- Industry

\- Segment



\### Calendar



\- Date

\- Month

\- Month Number

\- Year



\### Country



Used as a shared dimension for geographic analysis and budget comparison.



\---



\## Model Highlights



✔ Star Schema Design



✔ Two Fact Tables



✔ Four Dimension Tables



✔ One-to-Many Relationships



✔ Dedicated Calendar Table



✔ Separate Budget Table for Variance Analysis



✔ Optimized Data Model for Reporting



\---



\#  Key DAX Measures



The dashboard includes several custom measures, including:



| Measure | Description |

|----------|-------------|

| Total Revenue | Total sales revenue |

| Total Profit | Overall business profit |

| Total Orders | Number of customer orders |

| Total Units Sold | Total quantity sold |

| Profit Margin % | Profit as a percentage of revenue |

| Profit per Unit | Average profit earned per unit |

| Average Selling Price | Average selling price of products |

| Average Discount % | Average customer discount |

| Revenue Variance | Difference between actual and budget revenue |

| Revenue Variance % | Revenue variance percentage |

| Revenue per Customer | Average revenue generated per customer |

| Profit per Customer | Average profit generated per customer |



\---



\#  Dashboard Pages



\##  1. Overview



Provides a high-level summary of business performance using interactive KPI cards and visualizations.



\### Visuals Included



\- Total Revenue

\- Total Profit

\- Revenue by Country (Map)

\- Profit by Category

\- Top 10 Products by Revenue

\- Revenue by Salesperson

\- Year Filter

\- Month Filter

\- Country Filter

\- Product Filter

\- Category Filter



\*\*Purpose\*\*



Allows executives to quickly understand overall business performance and identify high-performing products, countries, and salespeople.



\---



\##  2. Profit Analysis



Focuses on product profitability and supplier contribution.



\### Visuals Included



\- Total Units Sold

\- Revenue by Product (Treemap)

\- Top 10 Products by Profit

\- Revenue by Supplier



\*\*Purpose\*\*



Helps identify profitable products and suppliers contributing the most revenue.



\---



\##  3. Performance Summary



Summarizes key financial KPIs and business performance metrics.



\### KPIs Included



\- Profit Margin %

\- Profit per Unit

\- Average Selling Price

\- Average Discount %

\- Total Orders

\- Revenue Variance

\- Revenue Variance %



\### Charts



\- Revenue vs Profit per Customer

\- Revenue Trend by Year



\*\*Purpose\*\*



Provides management with important performance indicators for financial decision-making.



\---



\##  4. Supplier Details (Drill-through)



A dedicated Drill-through page that provides detailed supplier-level analysis.



Users can right-click a supplier from another report page and drill through to view supplier-specific metrics.



\### Metrics Included



\- Total Revenue

\- Total Profit

\- Units Sold

\- Unit Price



\*\*Purpose\*\*



Allows detailed investigation of supplier performance without cluttering the main dashboard.



\---



\##  5. Product KPI Tooltip



A custom tooltip page displaying important KPIs when hovering over supported visuals.



\### KPIs Included



\- Total Revenue

\- Total Profit

\- Units Sold

\- Unit Price



\*\*Purpose\*\*



Improves dashboard usability by providing additional information without navigating away from the report.



\---



\#  Dashboard Features



\- Interactive Slicers

\- KPI Cards

\- Navigation Buttons

\- Bookmarks

\- Drill-through Page

\- Custom Tooltip

\- Cross-filtering

\- Dynamic Visual Interactions

\- Treemap Visualization

\- Map Visualization

\- Top 10 Product Analysis

\- Supplier Performance Analysis

\- Budget vs Actual Analysis

\- Finance KPI Dashboard

\- Star Schema Data Model



\---



\#  Business Insights



Some key insights generated from the dashboard include:



\- Total Revenue of \*\*185.95M\*\*

\- Total Profit of \*\*43.79M\*\*

\- Over \*\*400K Units Sold\*\*

\- Electronics category contributes the highest share of profit.

\- TechSource is the leading supplier by revenue.

\- Smartphone products generate the highest profit.

\- Revenue distribution can be analyzed geographically using the interactive map.

\- Budget variance metrics help monitor business performance against planned targets.



\---



\#  Tools \& Technologies



\- Power BI Desktop

\- Power Query

\- DAX (Data Analysis Expressions)

\- Data Modeling

\- Star Schema

\- Microsoft Excel



\---



\#  Repository Structure



```

Sales-Profitability-Dashboard/

│

├── Dashboard.pbix

├── Dataset.xlsx

├── README.md

│

├── Screenshots/

│   ├── Overview.png

│   ├── Profit Analysis.png

│   ├── Performance Summary.png

│   ├── Supplier Drill-through.png

│   ├── Tooltip.png









\#  Skills Demonstrated



\- Business Intelligence

\- Dashboard Development

\- Data Modeling

\- Star Schema Design

\- DAX Calculations

\- Power Query

\- Data Visualization

\- KPI Reporting

\- Financial Analysis

\- Budget Variance Analysis

\- Interactive Reporting

\- Drill-through Implementation

\- Custom Tooltips

\- Report Navigation

\- Analytical Storytelling



\---



\#  Author



\*\*Dayasre C M\*\*





