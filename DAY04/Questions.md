# DAY 04 - Pandas Filtering & Sorting

## Problem 1: Advanced Filtering

**Description:**
Load the following DataFrame.
1. Filter students who scored above 80 AND are younger than 35.
2. Filter students who scored below 85 OR are older than 35.
3. Filter students whose names start with 'A' or 'B'.

**Input:**
```python
data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David', 'Eve'],
    'Age': [25, 30, 35, 40, 22],
    'Score': [85, 90, 95, 80, 75]
}
df = pd.DataFrame(data)
```

**Expected Output:**
```
Score > 80 and Age < 35:
    Name  Age  Score
0  Alice   25     85
1    Bob   30     90

Score < 85 or Age > 35:
    Name  Age  Score
3  David   40     80
4    Eve   22     75

Names starting with A or B:
    Name  Age  Score
0  Alice   25     85
1    Bob   30     90
```

---

## Problem 2: Sorting Data

**Description:**
Using the same DataFrame:
1. Sort by 'Score' in descending order.
2. Sort by 'Age' in ascending order, and then by 'Score' in descending order (multi-level sort).

**Expected Output:**
```
Sorted by Score (Descending):
      Name  Age  Score
2  Charlie   35     95
1      Bob   30     90
0    Alice   25     85
3    David   40     80
4      Eve   22     75

Sorted by Age (Asc) then Score (Desc):
      Name  Age  Score
4      Eve   22     75
0    Alice   25     85
1      Bob   30     90
2  Charlie   35     95
3    David   40     80
```
