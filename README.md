# 📊 Data Analyst Internship – Task 7  
## Basic Sales Summary using SQLite and Python

---

## 📌 Project Overview

This project demonstrates how to integrate SQL with Python to perform basic sales analysis. The main goal was to create a small SQLite database, store structured sales data inside it, execute SQL aggregation queries, and visualize the results using Python.

Instead of running SQL separately in a database tool, this project shows how SQL queries can be executed directly inside Python. This approach is very useful in real-world data analysis where database querying and data visualization are combined in a single workflow.

---

## 🎯 Objective of the Task

The objective of this task was to:

- Create a SQLite database file named `sales_data.db`
- Create a single table named `sales`
- Insert structured sales data into the table
- Run SQL queries using GROUP BY and aggregation functions
- Display the results using print statements
- Generate a simple bar chart using matplotlib
- Save the chart as an image file

This task helps in understanding how SQL works inside Python and how summarized insights can be generated from raw data.

---

## 🛠 Tools and Technologies Used

- Python
- SQLite (built into Python via sqlite3)
- pandas
- matplotlib
- Google Colab

SQLite was used because it is lightweight and does not require installation. Pandas was used to load and manipulate data easily. Matplotlib was used to visualize the results.

---

## 📂 Dataset Information

The Superstore Sales dataset was used for this task.

From the dataset, the following columns were selected:

- Product Name
- Sales

Since the dataset did not contain a Quantity column, each row was treated as one unit sold. Therefore:

- Quantity was assumed as 1 for every record
- Revenue was calculated using SUM(Sales)

This approach keeps the structure simple while still fulfilling the requirement of using aggregation functions.

---

## 🗄 Database Creation Process

A SQLite database file named `sales_data.db` was created using:

```python
import sqlite3
conn = sqlite3.connect("sales_data.db")
```

After connecting to the database, a table named `sales` was created using pandas:

```python
df_small.to_sql("sales", conn, if_exists="replace", index=False)
```

The table structure contains:

- product
- quantity
- price

The data was inserted directly from the pandas DataFrame into the SQLite database.

---

## 🧮 SQL Query Execution

The main SQL query executed in this project was:

```sql
SELECT 
    product,
    SUM(quantity) AS total_quantity,
    SUM(price) AS total_revenue
FROM sales
GROUP BY product
ORDER BY total_revenue DESC
LIMIT 10;
```

Explanation of the query:

- SUM(quantity) calculates total units sold per product.
- SUM(price) calculates total revenue per product.
- GROUP BY product groups rows based on product names.
- ORDER BY total_revenue DESC sorts products from highest revenue to lowest.
- LIMIT 10 displays only the top 10 revenue-generating products.

This query helps in identifying the best-performing products based on revenue.

---

## 📊 Loading SQL Results into Python

The SQL results were loaded into pandas using:

```python
import pandas as pd
result = pd.read_sql_query(query, conn)
```

Pandas converts the SQL output into a DataFrame, which makes it easier to analyze and visualize.

The results were printed using:

```python
print(result)
```

---

## 📈 Data Visualization

A bar chart was created using matplotlib:

```python
result.plot(kind='bar', x='product', y='total_revenue')
```

The chart shows:

- X-axis: Product Name
- Y-axis: Total Revenue

The chart was saved using:

```python
plt.savefig("sales_chart.png")
```

This visualization makes it easy to understand which products generate the highest revenue.

---

## 📁 Project Files Included

- train.csv (Dataset)
- sales_data.db (SQLite database file)
- sales_chart.png (Generated bar chart)
- task7_sales_summary.ipynb (Notebook file)
- README.md (Project documentation)

---

## 💡 Why This Approach is Useful

Using SQL inside Python provides several benefits:

- Efficient data storage and structured querying
- Ability to use powerful SQL aggregation functions
- Seamless integration with Python for further analysis
- Easy visualization using Python libraries
- Real-world workflow simulation for data analysts

Instead of switching between tools, everything is handled inside one environment.

---

## 🎓 Key Learning Outcomes

From this project, the following skills were developed:

- Connecting Python to a SQLite database
- Creating and managing SQL tables
- Writing SQL queries with GROUP BY and SUM
- Importing SQL results into pandas
- Visualizing summarized data using matplotlib
- Understanding how database querying integrates with data analysis

---

## 🚀 Conclusion

This project demonstrates a simple and practical workflow:

1. Store structured data in a SQLite database  
2. Query the database using SQL  
3. Import results into Python  
4. Generate summarized insights  
5. Visualize findings  

