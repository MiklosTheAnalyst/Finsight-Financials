# Finsight-Financial Performance Dashboard
Power BI | Business Intelligence | Financial Analytics
## Project Overview
This project analyses the financial performance of FinSight Distribution & Consumer Products Ltd., a fictional Nigerian FMCG distribution business operating across multiple commercial locations.
The project uses a supplied financial transaction workbook covering 1 January 2024 to 31 December 2025. The objective is to build a Power BI financial reporting solution that explains why revenue growth has not translated into comparable profit growth.
The analysis focuses on the monthly Profit and Loss (P&L) statement, year-over-year and month-over-month performance, expense drivers, and branch- and department-level cost analysis.
## Central business question: Revenue has increased significantly from 2024 to 2025. Why hasn't profit increased at the same rate?

## Project Objectives
•	Build an interactive monthly Profit and Loss statement.
•	Compare financial performance across 2024 and 2025.
•	Identify the expense categories contributing to margin pressure.
•	Evaluate branch-level and department-level financial performance.
•	Provide evidence-based recommendations for executive management.
## Tools and Technologies
•	Power Query: Data profiling, cleaning, and transformation
•	Power BI: Data modelling, reporting, and dashboard development
•	DAX: Financial measures and time intelligence
•	GitHub: Project versioning and portfolio documentation
### Dataset Structure

| Table | Description |
|---|---|
| FactFinancialTransactions | Contains financial transaction records and monetary values. |
| ChartOfAccounts_PL | Defines account classifications and Profit & Loss reporting structure. |
| DimAccount | Provides general ledger account details. |
| DimDepartment | Contains departmental information. |
| DimBranch | Provides branch and geographical details. |
| DimCostCentre | Contains cost centre classifications and responsibilities. |
| DataDictionary | Documents dataset fields and their business meanings. |
## Data Preparation & Cleaning
Data preparation involves reviewing and transforming the raw financial dataset to ensure consistency, accuracy, and readiness for analysis.
Key preparation activities include:

- Inspecting the dataset for missing values, duplicate records, and inconsistencies.
- Reviewing blank entries in key categorical fields, particularly DepartmentID and CostCentreID.
- Ensuring appropriate data types for dates, financial values, and categorical variables.
- Validating transaction records and checking relationships between the fact and dimension tables.
- Preparing the dataset for financial calculations, reporting, and visualization.
**Tools Used:** Power Query.
  ## Data Modelling
  The project adopts a **Star Schema architecture** in Power BI to establish a structured and efficient data model for financial analysis.
The model consists of a central fact table, FactFinancialTransactions, connected to four dimension tables:

- **FactFinancialTransactions:** Stores financial transaction records and monetary values.
- **ChartsofAccount-PL:** Provides account classifications and Profit & Loss reporting details.
- **Department:** Contains departmental information for cost attribution.
- **Branch:** Provides geographical and branch-level information.
- **CostCentre:** Classifies operational and administrative cost centres.
- **Date:** Calendar for time intelligence
  ![Data Model](Images/DataModel.png)
  Data Model using Star-schema  connecting financial transactions with account, department, branch, cost-centre, and date dimensions.
  ## Financial Analysis & DAX Measures

DAX (Data Analysis Expressions) is used to develop financial measures and calculations that support dynamic reporting and performance evaluation.
Key financial metrics include:

- **Total Revenue:** Measures income generated from business operations.
- **Cost of Sales (COGS):** Evaluates the direct costs associated with sales.
- **Gross Profit:** Determines revenue remaining after deducting the cost of sales.
- **Operating Expenses:** Tracks the costs incurred in running business operations.
- **Net Profit Before Tax (NPBT):** Evaluates profitability before tax deductions.
- **Gross Profit Margin:** Measures gross profitability relative to revenue.
- **Net Profit Margin:** Evaluates the percentage of revenue retained as profit before tax.
- **Period Analysis:** Tracks financial performance across yearly and monthly periods.

## Dashboard Development & Visualization

An interactive financial dashboard is developed in Power BI to provide a comprehensive view of the company's financial performance.
The dashboard focuses on the following analytical areas:
- **Executive Financial Overview:** Presents key financial indicators, including revenue, gross profit, operating expenses, and net profit before tax.
- **Profit & Loss Analysis:** Provides a structured breakdown of revenue, cost of sales, operating expenses, and profitability.
- **Expense Analysis:** Identifies major expense categories and their contributions to overall operating costs.
- - **Period Analysis:** Examines monthly and yearly changes in revenue and profit performance.
- **Branch & Department Performance:** Evaluates financial performance and cost efficiency across different business units.
  ![Data Model](Images/Dashboard.png)
  
  Executive Financial Overview
   ___
   ![Data Model](Images/ProfitandLoss.png)

Profit and Loss Analysis
___
![Data Model](Images/CostSummary.png) 

Revenue and Profitability Trends ( MoM and YoY Analysis)
___
![Data Model](Images/ExpenseBreakdown.png))

Expense Analysis
___
![Data Model](Images/BranchEfficiency.png)

Branch Performance
___
![Data Model](Images/DepartmentEfficiency.png)

Department Efficiency 
___
![Data Model](Images/PeriodEfficiency.png)
___
## Business Recommendations & Conclusion
- **Strengthen cost control:** Monitor operating expenses and identify areas of unnecessary spending.
- **Improve profitability:** Evaluate cost drivers affecting profit margins and take corrective action.
- **Enhance financial monitoring:** Use interactive Power BI reports to track revenue, expenses, and profitability regularly.
- **Support informed decisions:** Use branch and departmental performance reports to guide resource allocation and operational improvements.

**Conclusion:** FinSight Financial Analytics provides an interactive approach to financial reporting, helping management investigate the gap between revenue growth and profitability while improving cost visibility and financial decision-making.
## Project Structure

```text
FinSight-Financial-Analytics/
│
├── Dataset/
│   └── FinSight_Financial_Analytics_Project.xlsx
│
├── PowerBI/
│   └── FinSight_Financial_Analytics.pbix
│
├── images/
│   ├── datamodel.png
│   ├── executive_dashboard.png
│   ├── profit_loss.png
│   ├── cost_summary.png
│   ├── expense_analysis.png
│   ├── branch_efficiency.png
|   ├── department_efficiency.png
|   ├── period_comparison.ng

│
├── Documentation/
│   └── DAX_Measures.md
│
└── README.md
```
### Repository Contents

- **Dataset:** Contains the source financial dataset.
- **PowerBI:** Stores the Power BI report file.
- **images:** Contains the data model and dashboard screenshots.
- **Documentation:** Contains supporting project documentation and DAX measures.
- **README.md:** Provides an overview of the project, methodology, and key findings.
  ## Author & Contact

**Author:** Ayanleye Pelumi.M 
**Role:** Financial Data Analyst | Power BI Developer

**Connect with me:**
- **Email:** miklospelumi@gmail.com
  
