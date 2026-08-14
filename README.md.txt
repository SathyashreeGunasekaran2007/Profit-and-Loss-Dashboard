# 📊 Profit & Loss Dashboard

## 📌 Project Overview

This project is an interactive **Profit & Loss Dashboard** developed using **Microsoft Power BI**.

The dashboard provides a clear overview of financial performance by analyzing **revenue, costs, expenses, gross profit, and net profit**. Interactive filters and visualizations allow users to explore financial performance across different years, months, and products.

## 🎯 Objectives

* Analyze total revenue and costs.
* Track gross profit and net profit.
* Analyze monthly revenue and profit trends.
* Understand expenses by category.
* Monitor Revenue Year-over-Year (YoY) performance.
* Provide an interactive financial summary.
* Support data-driven financial decision-making.

## 🛠️ Tools & Technologies

* **Microsoft Power BI**
* **Power Query**
* **DAX**
* **Excel**
* **Data Modeling**
* **GitHub**

## 📂 Data Model

The project contains the following tables:

### Calendar

* Date
* Month
* Month Number
* Year
* YearMonth

### Sales

* Date
* Product
* Cost
* Revenue

### Expenses

* Date
* Category
* Expense Amount

### P&L Breakdown

Used to create the Profit & Loss breakdown visualization.

### Calc_Measures

Contains calculated measures and dashboard commentary.

## 📈 Dashboard Features

### 💰 KPI Cards

The dashboard displays:

* **Total Revenue**
* **Gross Profit**
* **Net Profit**
* **Revenue YoY %**

### 📊 Revenue Analysis

The **Monthly Revenue Trend** visual shows how revenue changes over different periods.

### 📉 Profit Analysis

The **Net Profit Over Trend** visual helps analyze changes in profitability over time.

### 📊 Profit & Loss Breakdown

The waterfall-style visualization shows how revenue and expenses contribute to the overall profit.

### 💸 Expenses by Category

The dashboard analyzes expenses across different categories to identify major areas of spending.

### 📋 Financial Summary

A financial summary table provides period-wise information about:

* Total Revenue
* Total Cost
* Gross Profit
* Other financial metrics

### 🔎 Interactive Filters

The dashboard can be filtered using:

* **Year**
* **Product**
* **Month**

These filters allow users to perform detailed financial analysis.

## 📸 Dashboard Preview

### Profit & Loss Dashboard

![Profit and Loss Dashboard](screenshots/profit-loss-dashboard.png)

### Data Model

![Power BI Data Model](screenshots/data-model.png)

## 📁 Project Structure

```text
PowerBI-Profit-Loss-Dashboard/
│
├── dataset/
│   └── sales_data.xlsx
│
├── screenshots/
│   ├── profit-loss-dashboard.png
│   └── data-model.png
│
├── Readme.md
│
└── sathyaproject.pbix
```

## 🧮 Key DAX Concepts

The dashboard uses DAX measures for calculations such as:

* Total Revenue
* Total Cost
* Gross Profit
* Net Profit
* Revenue YoY %
* Expense Analysis
* Profit & Loss calculations

## 💡 Key Insights

The dashboard helps users:

* Monitor overall revenue performance.
* Compare revenue and costs.
* Identify changes in profitability.
* Understand expense categories.
* Analyze financial trends.
* Make better business decisions using data.

## 🚀 How to Use

1. Download the `.pbix` file from this repository.
2. Open it using **Microsoft Power BI Desktop**.
3. Refresh the data if required.
4. Use the Year, Product, and Month filters.
5. Interact with the charts and tables to explore the financial data.

## 📚 Skills Demonstrated

* Power BI
* Power Query
* DAX
* Data Cleaning
* Data Transformation
* Data Modeling
* Data Visualization
* KPI Development
* Financial Analysis
* Dashboard Design
* Business Intelligence

## 👩‍💻 Author

**Sathyashree G**

Aspiring Software Developer | Data Analytics & Business Intelligence Enthusiast

---

⭐ If you find this project useful, consider giving the repository a star!
