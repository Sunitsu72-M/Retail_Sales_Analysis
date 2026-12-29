# Retail Sales Analysis

## Project Overview

Retail Sales Analysis is an end-to-end data analytics project focused on analyzing retail sales data to identify business insights, evaluate product performance, understand customer purchasing behaviour, and visualize key business metrics.

The project uses Python for data inspection, cleaning, exploratory data analysis (EDA), and visualization, along with Power BI to build an interactive business dashboard.

## Project Objectives

- Analyze overall retail sales performance.
- Identify top-performing products and categories.
- Understand customer purchasing behaviour.
- Calculate important business metrics such as total revenue, total quantity sold, and average order value.
- Build an interactive Power BI dashboard for business performance monitoring.

## Tools and Technologies

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Business Intelligence:** Microsoft Power BI
- **Development Environment:** VS Code, Jupyter Notebook
- **Version Control:** Git and GitHub

## Project Structure

```text
Retail_Sales_Analysis/
│
├── dataset/
│   ├── raw/
│   │   └── sales_data.csv
│   │
│   └── processed/
│       └── cleaned_sales_data.csv
│
├── notebooks/
│   ├── 01_data_inspection.ipynb
│   ├── 02_data_cleaning.ipynb
│   └── 03_exploratory_data_analysis.ipynb
│
├── visualizations/
│   ├── revenue_by_product.png
│   ├── revenue_by_category.png
│   ├── revenue_by_customer.png
│   ├── quantity_by_product.png
│   └── order_revenue_distribution.png
│
├── reports/
│   └── retail_sales_analysis_report.md
│
├── dashboard/
│   ├── Retail_Sales_Dashboard.pbix
│   └── dashboard_preview.png
│
├── src/
│
├── environment_test.ipynb
├── .gitignore
└── README.md
```

## Dataset Overview

The project uses a sample retail sales dataset containing 10 records and 6 columns.

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Customer | Customer name |
| Product | Product purchased |
| Category | Product category |
| Quantity | Number of units purchased |
| Price | Price per unit |

A Revenue column was created using:

```python
df['Revenue'] = df['Quantity'] * df['Price']
```

**Note:** The dataset is a small sample dataset used for learning and demonstrating data analytics techniques.

## Data Analysis Process

### 1. Data Inspection

- Loaded the raw sales dataset using Pandas.
- Checked dataset shape, columns, data types and sample records.
- Analyzed missing values and duplicate records.
- Examined descriptive statistics and categorical distributions.

### 2. Data Cleaning

- Checked for missing values.
- Identified duplicate records.
- Verified data types.
- Checked invalid quantity and price values.
- Validated customer, product and category values.
- Saved the validated dataset as a processed CSV file.

### 3. Exploratory Data Analysis (EDA)

Performed analysis to understand:

- Overall sales performance.
- Product-wise revenue and quantity.
- Category-wise revenue and quantity.
- Customer-wise revenue and purchasing behaviour.
- Order-level revenue distribution.

### 4. Data Visualization

Created the following visualizations using Python:

- Revenue by Product
- Revenue Contribution by Category
- Revenue by Customer
- Quantity Sold by Product
- Order Revenue Distribution

## Key Business Insights

Based on the sample dataset:

| Business Metric | Result |
|---|---:|
| Total Revenue | ₹165,600 |
| Total Quantity Sold | 14 |
| Total Orders | 10 |
| Average Order Value | ₹16,560 |
| Total Customers | 6 |
| Total Products | 4 |

### Product Performance

- Laptop generated the highest revenue of ₹135,000.
- Monitor generated ₹24,000.
- Keyboard generated ₹3,600.
- Mouse generated ₹3,000.

### Category Performance

- Electronics contributed ₹159,000 to total revenue.
- Accessories contributed ₹6,600.
- Electronics accounted for approximately 96% of total revenue.

### Customer Performance

- Sneha generated the highest customer revenue of ₹46,500.
- Priya generated ₹46,200.
- Rahul generated ₹45,500.

## Power BI Dashboard

An interactive Power BI dashboard was developed to monitor retail business performance.

### Dashboard Features

- Total Revenue KPI
- Total Quantity Sold KPI
- Total Orders KPI
- Average Order Value KPI
- Revenue by Product chart
- Revenue by Category chart
- Revenue by Customer chart
- Quantity Sold by Product chart
- Category slicer
- Customer slicer

The slicers allow users to filter the dashboard dynamically and analyze sales performance based on selected categories and customers.

### Dashboard Preview

![Retail Sales Analysis Power BI Dashboard](dashboard/dashboard_preview.png)

**Power BI File:** `dashboard/Retail_Sales_Dashboard.pbix`

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/Sunitsu72-M/Retail_Sales_Analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd Retail_Sales_Analysis
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

For Windows CMD:

```bash
.venv\Scripts\activate
```

### 5. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks in the `notebooks/` directory and execute them in sequence.

### 7. Open the Power BI Dashboard

Open `dashboard/Retail_Sales_Dashboard.pbix` using Microsoft Power BI Desktop.

## Business Recommendations

Based on the analysis of the sample dataset:

- Monitor the performance of high-revenue products such as laptops.
- Explore opportunities to increase revenue from accessories.
- Analyze customer purchasing patterns to identify opportunities for repeat purchases.
- Use interactive dashboards to monitor important business metrics.

## Future Scope

- Analyze a larger and more realistic retail sales dataset.
- Perform time-based sales analysis.
- Identify sales trends and seasonal patterns.
- Build more advanced customer segmentation.
- Apply machine learning techniques for sales forecasting.
- Develop additional interactive Power BI reports.

## Conclusion

This project demonstrates an end-to-end data analytics workflow, starting from raw data inspection and cleaning to exploratory analysis, visualization, business reporting, and interactive dashboard development.

It provides practical experience in Python-based data analysis, business intelligence, data visualization, and communicating business insights through data.

---

**Project:** Retail Sales Analysis  
**Technologies:** Python | Pandas | NumPy | Matplotlib | Seaborn | Power BI | Git | GitHub