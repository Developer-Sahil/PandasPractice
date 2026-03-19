# DAY 01 - Pandas Basics: Series & DataFrame Creation

## Problem 1: Create and Inspect a Series

**Description:**
Create a Pandas Series from a Python list containing the numbers [10, 20, 30, 40, 50]. Assign custom index labels ['a', 'b', 'c', 'd', 'e'] to it. Then print the Series, its data type, and the value at index 'c'.

**Input:**
```python
my_list = [10, 20, 30, 40, 50]
index_labels = ['a', 'b', 'c', 'd', 'e']
```

**Expected Output:**
```
Series:
a    10
b    20
c    30
d    40
e    50
dtype: int64

Data type: int64
Value at index 'c': 30
```

---

## Problem 2: Create a DataFrame from a Dictionary

**Description:**
Create a Pandas DataFrame from the following dictionary representing student scores. Then print the DataFrame, its shape, and the column names.

**Input:**
```python
data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David'],
    'Age': [25, 30, 35, 40],
    'Score': [85, 90, 95, 80]
}
```

**Expected Output:**
```
DataFrame:
      Name  Age  Score
0    Alice   25     85
1      Bob   30     90
2  Charlie   35     95
3    David   40     80

Shape: (4, 3)
Columns: Index(['Name', 'Age', 'Score'], dtype='object')
```

---

## Problem 3: Inspecting DataFrame Properties

**Description:**
Using the DataFrame created in Problem 2, print:
1. The first 2 rows using `head()`.
2. The data types of each column using `dtypes`.
3. A summary of statistics using `describe()`.

**Expected Output:**
```
First 2 rows:
    Name  Age  Score
0  Alice   25     85
1    Bob   30     90

Column Data Types:
Name     object
Age       int64
Score     int64
dtype: object

Summary Statistics:
             Age      Score
count   4.000000   4.000000
mean   32.500000   87.500000
std     6.454972    6.454972
min    25.000000   80.000000
25%    28.750000   83.750000
50%    32.500000   87.500000
75%    36.250000   91.250000
max    40.000000   95.000000
```
