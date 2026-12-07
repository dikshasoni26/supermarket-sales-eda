# Supermarket Sales Analysis – Python EDA

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a Supermarket Sales dataset using Python.

The dataset contains 1,000 transactions across different branches and cities, providing information about customer types, gender, product lines, quantities, sales, payment methods, and customer ratings.

The purpose of this project is to explore sales performance, understand customer purchasing behaviour, and identify meaningful business insights through data analysis.

## 🎯 Project Objective

- Understand and explore the supermarket sales dataset.
- Analyze sales performance across different branches and cities.
- Compare purchasing behaviour between male and female customers.
- Analyze sales based on customer types.
- Identify product lines with higher sales and quantities sold.
- Explore customer ratings across different product lines.
- Analyze payment methods and transaction patterns.
- Generate meaningful business insights through data analysis.

## 📂 Dataset Information

- **Dataset:** Supermarket Sales
- **Total Records:** 1,000
- **Total Columns:** 17

### Dataset Features

- Invoice ID
- Branch
- City
- Customer type
- Gender
- Product line
- Unit price
- Quantity
- Tax 5%
- Total
- Date
- Time
- Payment
- cogs
- gross margin %
- gross income
- Rating

## 🛠️ Tools & Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 🔍 Analysis Performed

- Data loading and inspection
- Dataset exploration and summary statistics
- Missing value and duplicate checking
- Gender-wise customer analysis
- Customer type analysis
- Product line analysis
- Branch-wise and city-wise sales analysis
- Quantity sold analysis
- Customer rating analysis
- Payment method analysis
- Grouping, aggregation, sorting, and data visualization

## 📊 Project Visualizations

### 1. Sales by Product Line

![Sales by Product Line](sales_by_productline.png)

### 2. Sales by City

![Sales by City](Sales_by_city.png)

### 3. Customer Analysis

![Customer Analysis](customer_analysis.png)

### 4. Payment Method Analysis

![Payment Method Analysis](payment_method_analysis.png)

## 📈 Key Observations

1. No duplicate records were found in the dataset.
2. Female customers had a higher average transaction value than male customers.
3. Member customers had a higher average transaction value than Normal customers.
4. Food and Beverages received the highest average customer rating of approximately 7.11.
5. Branch A recorded the highest number of transactions.
6. Naypyitaw generated the highest total sales of approximately 110,568.71.
7. Electronic Accessories had the highest quantity sold, with 971 units.
8. Health and Beauty had the lowest quantity sold, with 854 units.
9. E-wallet and Cash were frequently used payment methods, while Credit Card was used less frequently.

## 📝 Conclusion

Through this exploratory data analysis, I explored supermarket sales performance across different branches, cities, product lines, customer types, genders, and payment methods.

The analysis showed that Naypyitaw generated the highest total sales, while Branch A recorded the highest number of transactions. Electronic Accessories had the highest quantity sold, whereas Health and Beauty had the lowest quantity sold.

Female customers and Member customers had higher average transaction values in their respective comparisons. Food and Beverages received the highest average customer rating.

Overall, this project helped me develop practical skills in data exploration, data manipulation, grouping, aggregation, and visualization using Python. It also helped me understand customer purchasing behaviour and identify useful patterns in supermarket sales data.

## 📁 Repository Contents
- `supermarket_sales - Sheet1.csv` - The dataset CSV file.
- `Supermarket_Sales_Analysis.ipynb` – Jupyter Notebook containing the completed analysis.
- `README.md` – Project documentation.
- `sales_by_productline.png` – Product line sales visualization.
- `sales_by_city.png` – City-wise sales visualization.
- `customer_analysis.png` – Customer analysis visualization.
- `payment_method_analysis.png` – Payment method visualization.

## ▶️ How to Run This Project

1. Clone or download this repository.
2. Install the required libraries:

   `pip install pandas numpy matplotlib seaborn`

3. Open the notebook using Jupyter Notebook.
4. Make sure the dataset CSV file is available in the working directory.
5. Run the notebook cells to view the analysis.

