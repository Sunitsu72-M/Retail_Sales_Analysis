## Retail Sales Analysis Report

#### 1. Project Overview

This project analyzes retail sales data using Python
and its data analysis libraries.

The objective is to understand sales performance,
identify important business patterns, and generate
actionable insights from the dataset.

#### 2. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

#### 3. Dataset Overview

The dataset contains retail transaction records with
the following columns:

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Customer | Name of the customer |
| Product | Product purchased |
| Category | Product category |
| Quantity | Number of units purchased |
| Price | Price per unit |

###### Dataset Statistics

- Total Records: 10
- Total Columns: 6
- Unique Customers: 6
- Unique Products: 4
- Product Categories: 2
- Total Orders: 10

#### 4. Key Business Findings

###### Overall Sales Performance

- Total Revenue: ₹1,65,600
- Total Quantity Sold: 14 units
- Total Orders: 10
- Average Order Value: ₹16,560

###### Product Performance

- Laptop generated the highest revenue of ₹1,35,000.
- Mouse had the highest sales quantity with 6 units.
- Monitor generated ₹24,000 in revenue.
- Keyboard generated ₹3,600 in revenue.

###### Category Performance

- Electronics generated ₹1,59,000 in revenue.
- Accessories generated ₹6,600 in revenue.
- Electronics contributed approximately 96% of total revenue.

###### Customer Performance

- Sneha generated the highest revenue of ₹46,500.
- Rohit generated the lowest revenue of ₹2,400.
- Sneha purchased the highest quantity of products (4 units).

###### Order Performance

- The highest individual order revenue was ₹45,000.
- Three orders generated ₹45,000 each.
- The lowest individual order revenue was ₹500.

#### 5. Data Visualizations

The following visualizations were created using Matplotlib and Seaborn to understand retail sales performance.

###### i. Revenue by Product

![Revenue by Product](../visualizations/revenue_by_product.png)

###### ii. Revenue Contribution by Category

![Revenue by Category](../visualizations/revenue_by_category.png)

###### iii. Revenue by Customer

![Revenue by Customer](../visualizations/revenue_by_customer.png)

###### iv. Quantity Sold by Product

![Quantity by Product](../visualizations/quantity_by_product.png)

###### v. Order Revenue Distribution

![Order Revenue Distribution](../visualizations/order_revenue_distribution.png)


#### 6. Business Recommendations

- Monitor Laptop sales closely because they generate the highest revenue.
- Explore opportunities to increase Accessories revenue.
- Study purchasing patterns of high-value customers.
- Use sales quantity and revenue together when evaluating product performance.

#### 7. Conclusion

This project demonstrates how Python can be used to analyze retail sales data and identify meaningful business insights.

Through data inspection, cleaning, exploratory data analysis, and visualization, we identified important patterns in product performance, category contribution, customer purchasing behaviour, and order revenue.

The analysis provides a foundation for further business intelligence and dashboard development.

#### 8. Future Scope

- Develop an interactive Power BI dashboard.
- Perform more detailed customer segmentation.
- Analyze sales trends using a larger dataset.
- Build additional business performance metrics.