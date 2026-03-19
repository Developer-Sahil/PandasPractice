# DAY 02 - Pandas Selection & Indexing

## Problem 1: Selecting Columns and Rows

**Description:**
Load the following DataFrame.
1. Select the 'Name' and 'Score' columns.
2. Select the row with index 2 (Charlie's data) using `iloc`.
3. Select the row for 'Bob' (if 'Name' was the index, but here use the position of Bob, which is index 1) using `loc` by label (assuming default index 0-3).

**Input:**
```python
data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David'],
    'Age': [25, 30, 35, 40],
    'Score': [85, 90, 95, 80]
}
df = pd.DataFrame(data)
```

**Expected Output:**
```
Selected Columns:
      Name  Score
0    Alice     85
1      Bob     90
2  Charlie     95
3    David     80

Row at pos 2 (iloc):
Name     Charlie
Age           35
Score         95
Name: 2, dtype: object

Row at label 1 (loc):
Name     Bob
Age       30
Score     90
Name: 1, dtype: object
```

---

## Problem 2: Conditional Selection

**Description:**
Using the same DataFrame:
1. Select rows where 'Score' is greater than 85.
2. Select rows where 'Age' is greater than 30 AND 'Score' is greater than 85 (should be just Charlie).

**Expected Output:**
```
Score > 85:
      Name  Age  Score
1      Bob   30     90
2  Charlie   35     95

Age > 30 and Score > 85:
      Name  Age  Score
2  Charlie   35     95
```

---

## Problem 3: Setting a New Index

**Description:**
Set the 'Name' column as the index of the DataFrame. Then select 'David's score using `loc`.

**Expected Output:**
```
DataFrame with new index:
         Age  Score
Name               
Alice     25     85
Bob       30     90
Charlie   35     95
David     40     80

Score for David: 80
```
