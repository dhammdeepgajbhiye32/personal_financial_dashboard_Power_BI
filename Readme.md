## 💰Personal Financial Dashboard

This Personal Finance interactive Power BI Dashboard is created for tracking and maintaing my own saving goals, here I have used the data of my own finance from last January 2025 till current, where I have divided my over all salary into 3 phase Income, Savings, and Expense and they also have the sub-components too.  

This Financial Dashboard contain the Main KPIs like Total Income **₹ 469.5K**, Total Savings **₹ 118K**, Total Expense **₹ 351.5K**, Saving % **25.13%**, Expense % **74.87%**, and Emergendy Fund **₹ 52K**, with interactive slicers for Year & Month, it also contain some amazing visuals like Bar chart, Donut chart, Line with Column chart and a Detailed Matrix.


---


## Table of Content

- [Project Overview](#-project-overview)
- [Dashboard Features](#-dashboard-features)
- [Dashboard Page](#-dashboard-page)
- [Key Performance Indicators (KPIs)](#-key-performance-indicators-kpis)
- [Visualization Used](#-visualizations-used)
- [Insights & Findings](#-insights--findings)
- [Data Preparations](#-data-preparation)
- [DAX Measures](#-dax-measures)
- [How to Use the Dashboard](#-how-to-use-the-dashboard)
- [Dataset Information](#️-dataset-information)
- [Project Structure](#️-project-structure)
- [Future Enhancement](#-future-enhancements)
- [Tools & Technologies](#️-tools--technologies)
- [Author](#-author)
- [Licence](#-license)


---


## 🎯 Project Overview

### Dashboard Objective

The Objective of this Dashboard is, that I can monitor my own **Financial Status like Income, Spendings and Expenses** with the help of **Interactive Visualization** and **Key Financial Metrics**.

### Business Problem

Managing personal finance can be challenging without proper visibility into spending habits and saving trends. This dashboard provides a centralized view of financial activities to support informed decision-makings.

### Key Goals

- Tracking **Monthly Income & Spendings**.
- Monitor **Saving Growth**.
- Identify major spending categories.
- Compare actual spending against budget.
- Imporve fianacial Planning.


---


## ✨ Dashboard Features

### Income Analysis

Analyze income trends across different months & sources.

### Express Analysis

Understand spending patterns & identify high-expense categories.

### Savings Tracking

Monitor monthly & cummulative savings performance.

### Budget Monitoring

Compare actual expenses against predefined budgets.

### Financial Health Metrics

Evaluates saving rate, expense ratio, and net cash flow.


---


## 📊 Dashboard Page

This Dashboard Contain only Single page where **6 KPIs** for **Total Net Worth, Total Savings, Total Expense, Savings %age, Expense %age, Emergency Funds**, **2 Interactive Slicers** for **Years & Months**, **1 Line & Column Chart** for **Total Income for Each Month**, **1 Bar Chart** for **Total Values by Different Types**, **1 Donut Chart** for **Showing Total Expense by Each Components**, and **1 Detailed Metric**.


![Dashboard Image](Images/Personal_Financial_Dashboard.png)


---



## 📈 Key Performance Indicators (KPIs)

This KPIs are the most important for traking my **Total Income, Total Net Worth, Total Savings, Total Expenses, Savings by %age, Expense by %age, and Emergency Funds**.

- Total Income **₹ 469.5K**
- Total Savings **₹ 118K**
- Total Expense **₹ 351.5K**
- Saving %age **25.13%**
- Expense %age **74.87%**
- Emergency Funds **₹ 52K**


---


## 📉 Visualizations Used

- 1 Line & Column Chart for Total Income for Each Month.
- 1 Bar Chart for Total Values by Different Types.
- 1 Donut Chart for Showing Total Expense by Each Components.
- 1 Detailed Metric.


---


## 💡 Insights & Findings

- Income remained stable throughout the year with noticeable growth during certain months.
- The most important Insight is that approx **75%** of the Income is used for **Expenses** and only **25%** were used for **Savings**.
- Approximately **₹ 52K** of Total Income is Saved as an **Emergency Fund**.
- From **Total Expense top 3** is using most of the amount which are **1st House Rent - 41%**, **2nd Sending to Mom - 23%**, and **3rd Groceries - 17%**.


---


## 🧹 Data Preparation

- For preparing this data I have used my own Financial Statements from **January 2025 to ongoing** with the help of **Excel**. Where the data has 3 important section **Income, Savings and Expenses** and in sub-components they have many fields.
- Corrected Date Formats.
- Standardized Component names.
- Created Month & Year Column.

---


## 🧮 DAX Measures

1. **Total Values**
- Total Values = SUM(FinData[Value])

2. **Total Income**
- Total Income = 
    CALCULATE(
        SUM(FinData[Value]),
        FinData[Type] = "Income")

3. **Total Expenses**
- Total Expense = 
    CALCULATE(
        SUM(FinData[Value]),
        FinData[Type] = "Expense")

4. **Saving %age**
- Saving % = 
    DIVIDE([Total Savings],
        [Total Income])

5. **Expense %age**
- Expense % = 
    DIVIDE([Total Expense],
        [Total Income])

6. **Emergency Fund**
- Emergency Fund Progress = 
    CALCULATE(
            SUM(FinData[Value]),
                FinData[Component] = "Emergency Funds")

7. **Type of Share %age**
- Type Share % = 
    DIVIDE(
            SUM(FinData[Value]),
                CALCULATE(
                        SUM(FinData[Value]),
                            ALL(FinData[Type])))


---


## 📖 How to Use the Dashboard

### Prerequisites

Before using this dashboard, ensure you have the following installed:

* Microsoft Power BI Desktop
* Access to the project files from this repository

### Installation Steps

1. Clone or download this repository.
2. Navigate to the `PowerBI` folder.
3. Open the `.pbix` file using Power BI Desktop.
4. If prompted, update the data source paths to match your local machine.
5. Refresh the dataset to load the latest data.

### Using the Dashboard

#### Filters & Slicers

* Use the Date slicer to analyze specific time periods.
* Filter data by Income, Expense, or Savings categories.
* Select individual categories for detailed analysis.

#### Interactive Visualizations

* Hover over charts to view detailed tooltips.
* Click on chart elements to cross-filter other visuals.
* Use drill-down features where available to explore detailed data.

#### Navigation

* Use the page tabs at the bottom to switch between dashboard sections.
* Navigate through:

  * Executive Summary
  * Income Analysis
  * Expense Analysis
  * Savings Analysis
  * Budget Monitoring

### Refreshing Data

To update the dashboard with new transactions:

1. Replace or update the source data file.
2. Open the Power BI report.
3. Click **Refresh** from the Home ribbon.
4. Verify that all visuals update correctly.

### Troubleshooting

#### Data Not Loading

* Verify that the source file path is correct.
* Ensure the data file exists in the specified folder.

#### Visuals Not Updating

* Refresh the dataset.
* Check for any data transformation errors in Power Query.

#### Performance Issues

* Close unnecessary applications.
* Refresh only when required.
* Use the latest version of Power BI Desktop.


---


## 🗂️ Dataset Information

The Dataset was manually created to simulate real-world personal finance transactions.

Data Structure
**Column**                                              **Description**
- Components                                            Expense/Income Coponents
- Date                                                  Transaction Date
- Type                                                  Saving or Expence
- Value                                                 Transaction Amount


---


## 🏗️ Project Structure

```bash
Personal-Finance-Dashboard
│
├── README.md
│
├── Dashboard
│   └── Personal_Finance_Dashboard.pbix
│
├── ├── Data
│   └── finance_data.xlsx
│
├── Images
│   ├── Personal_Financial_Dashboard.png
│
└── Documentation
    └── Personal_Financial_Dashboard_Report.pdf
```


---


## 🚀 Future Enhancements

- Investment Tracking: Track mutual funds, stocks, and fixed deposits
- Loan Management: Monitor EMI payments and outstanding balances.
- Goal-Based Savings: Track progress toward specific financial goals.

---


## 🛠️ Tools & Technologies

- Power BI: Used for dashboard creation and data visualization.
- Microsoft Excel: Used for data collection and preprocessing.
- DAX: Used for creating calculated measures and KPIs.
- Power Query: Used for data transformation and cleaning.


---


## 👨‍💻 Author

About the Creator

Dhammdeep Gajbhiye is a Data Analyst with expertise in SQL, Excel, Power BI, and Python. 
This project demonstrates practical skills in data visualization, financial analysis, and business intelligence.

Contact Information
- GitHub: https://github.com/dhammdeepgajbhiye32
- LinkedIn: www.linkedin.com/in/dhammadeep-gajbhiye-57b38b16a
- Email: dhammdeppgajbhiye32@gmail.com


---


## 📜 License

This project is intended for educational and portfolio purposes. Feel free to explore, learn, and provide feedback.
