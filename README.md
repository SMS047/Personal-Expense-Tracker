# Project: Personal Expense Tracker Analysis

## 1. Project Overview
The **Personal Expense Tracker** is a data analysis project designed to help individuals understand their financial habits over a specific period (June to December). By leveraging Python's powerful data science libraries, this project transforms raw tabular data into meaningful visual insights.

### Key Objectives
* **Track Spending:** Monitor expenses across fixed categories (e.g., Rent, Travelling, Food).
* **Visualize Distribution:** Use a **Pie Chart** to see which categories consume the largest portion of the budget.
* **Analyze Trends:** Use a **Bar Graph** to observe how total spending fluctuates from month to month.

---

## 2. Technology Stack
The project utilizes the following Python libraries:
* **Pandas:** For data manipulation, cleaning, and aggregation.
* **Matplotlib:** For creating static, animated, and interactive visualizations.
* **NumPy:** For numerical operations (used here for generating color maps).

---

## 3. Data Structure
The input data is a CSV file (`Myexpenses(JUN-DEC).csv`) organized in a matrix format:
* **Rows:** Expense Categories (Rent, Travelling, Food/Grocery, Miscellaneous).
* **Columns:** Time periods (June through December).
* **Totals:** The raw file includes pre-calculated "TOTAL" rows and columns, which must be handled during processing to avoid double-counting.

---

## 4. Code Explanation & Workflow

The Python script follows a linear pipeline: **Load $\rightarrow$ Clean $\rightarrow$ Analyze $\rightarrow$ Visualize**.

### Step 1: Loading the Data
We use Pandas to read the CSV file.
```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Load the dataset
df = pd.read_csv('Myexpenses(JUN-DEC).csv')

---
## 5. Data Cleaning

# Set category column as index
df.set_index('YEAR 2025', inplace=True)

# Remove pre-calculated totals to isolate raw data
df_clean = df.drop('TOTAL(monthly)', axis=0)
df_clean = df_clean.drop('TOTAL(Overall)', axis=1)

# Force numeric conversion
df_clean = df_clean.apply(pd.to_numeric, errors='coerce')

---
## 6. Data Aggregation

# Summing across columns for category totals
category_sums = df_clean.sum(axis=1)

# Summing across rows for monthly totals
monthly_sums = df_clean.sum(axis=0)
---
## 7. Data Visualisation

plt.figure(figsize=(14, 6))

# Subplot 1: Pie Chart
plt.subplot(1, 2, 1)
plt.pie(category_sums, labels=category_sums.index, autopct='%1.1f%%', ...)

# Subplot 2: Bar Graph
plt.subplot(1, 2, 2)
monthly_sums.plot(kind='bar', color='skyblue', ...)
---