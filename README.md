# Data Analytics Project 3

This repository contains data analytics tasks using Python, pandas, and SQLite.

## Files Included

- **Dataset for Data Analytics.csv**: The primary dataset used for the analysis.
- **sql_insights.ipynb**: A Jupyter Notebook that loads the dataset into an in-memory SQLite database and demonstrates how to extract insights using SQL queries.

## Key SQL Concepts Covered in the Notebook

The notebook (`sql_insights.ipynb`) covers the following SQL commands and concepts:
1. **SELECT**: Fetching specific columns.
2. **WHERE**: Filtering data based on specific conditions.
3. **ORDER BY**: Sorting data to find high-value or low-value items.
4. **GROUP BY & Aggregations**: Grouping data to perform operations like `COUNT()`, `SUM()`, and `AVG()`.

## How to Run

1. Make sure you have Python installed.
2. Install the necessary packages (if you haven't already):
   ```bash
   pip install pandas notebook
   ```
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook sql_insights.ipynb
   ```
4. Run the cells sequentially to load the data and execute the SQL queries.
