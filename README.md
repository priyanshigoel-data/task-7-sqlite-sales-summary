# SQLite Sales Summary Analysis

## Project Overview

This project demonstrates how to connect Python with a SQLite database, execute SQL queries, analyze the results using Pandas, and visualize the output using Matplotlib.

## Technologies Used

- Python
- SQLite3
- Pandas
- Matplotlib

## Database

A SQLite database (`sales_data.db`) contains a single table named `sales`.

### Table Structure

| Column | Data Type |
|---------|----------|
| id | INTEGER |
| product | TEXT |
| quantity | INTEGER |
| price | REAL |

## Features

- Creates a SQLite database
- Inserts sample sales records
- Executes SQL queries
- Calculates total quantity sold
- Calculates revenue by product
- Displays results using Pandas
- Generates a revenue bar chart

## SQL Query

```sql
SELECT
    product,
    SUM(quantity) AS total_qty,
    SUM(quantity * price) AS revenue
FROM sales
GROUP BY product;
```

## Output

| Product | Total Quantity | Revenue |
|---------|---------------:|---------:|
| Keyboard | 7 | 8400 |
| Laptop | 5 | 275000 |
| Mouse | 16 | 9600 |

## Visualization

The project generates a bar chart named:

```
sales_chart.png
```

## Author

Priyanshi Goel
