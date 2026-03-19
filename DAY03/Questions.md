# DAY 03 - Pandas Data Cleaning

## Problem 1: Handling Missing Values

**Description:**
Load the following DataFrame which contains missing values (`NaN`).
1. Count the number of missing values in each column.
2. Fill missing values in the 'Age' column with the mean age.
3. Drop rows where 'Score' is missing.

**Input:**
```python
import numpy as np
data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David', 'Eve'],
    'Age': [25, np.nan, 35, 40, np.nan],
    'Score': [85, 90, np.nan, 80, 95]
}
df = pd.DataFrame(data)
```

**Expected Output:**
```
Missing values per column:
Name     0
Age      2
Score    1
dtype: int64

DataFrame after filling Age with mean:
      Name   Age  Score
0    Alice  25.0   85.0
1      Bob  33.3   90.0
2  Charlie  35.0    NaN
3    David  40.0   80.0
4      Eve  33.3   95.0

DataFrame after dropping rows with missing Score:
      Name   Age  Score
0    Alice  25.0   85.0
1      Bob  33.3   90.0
3    David  40.0   80.0
4      Eve  33.3   95.0
```

---

## Problem 2: Removing Duplicates

**Description:**
Create a DataFrame with duplicate rows. 
1. Identify duplicate rows.
2. Remove duplicate rows, keeping the first occurrence.

**Input:**
```python
data = {
    'Name': ['Alice', 'Bob', 'Alice', 'Charlie', 'Bob'],
    'Age': [25, 30, 25, 35, 30],
    'Score': [85, 90, 85, 95, 90]
}
df = pd.DataFrame(data)
```

**Expected Output:**
```
Duplicate rows:
0    False
1    False
2     True
3    False
4     True
dtype: bool

DataFrame after removing duplicates:
      Name  Age  Score
0    Alice   25     85
1      Bob   30     90
3  Charlie   35     95
```

---

## Problem 3: Replacing Values

**Description:**
In the DataFrame from Problem 2 (after removing duplicates), replace 'Alice' with 'Alice Smith' and 'Bob' with 'Bob Jones'.

**Expected Output:**
```
DataFrame after substitutions:
          Name  Age  Score
0  Alice Smith   25     85
1    Bob Jones   30     90
3      Charlie   35     95
```
