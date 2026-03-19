# DAY 10 - Pandas Plotting & Visualization

## Problem 1: Basic Line Plot

**Description:**
Load the following time-series DataFrame.
1. Plot the 'Sales' and 'Profit' columns over 'Date'.
2. Add a title "Sales vs Profit Over Time".
3. Save the plot as `sales_profit.png`.

**Input:**
```python
import numpy as np
dates = pd.date_range(start='2023-01-01', periods=10, freq='D')
data = {
    'Date': dates,
    'Sales': np.random.randint(100, 500, size=10),
    'Profit': np.random.randint(20, 100, size=10)
}
df = pd.DataFrame(data)
df.set_index('Date', inplace=True)
```

**Expected Output:**
```
Plot generated and saved to sales_profit.png.
(Code should run without errors)
```

---

## Problem 2: Bar and Scatter Plots

**Description:**
Using the same DataFrame:
1. Create a bar plot of 'Sales'.
2. Create a scatter plot of 'Sales' vs 'Profit'.

**Expected Output:**
```
Bar plot generated.
Scatter plot generated.
(Code should run without errors)
```
