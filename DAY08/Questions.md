# DAY 08 - Pandas File I/O

## Problem 1: Reading and Writing CSV

**Description:**
1. Create a DataFrame and save it to a CSV file named `data.csv` (without the index).
2. Read `data.csv` back into a new DataFrame.
3. Print the read DataFrame.

**Input:**
```python
data = {
    'Name': ['Alice', 'Bob', 'Charlie'],
    'Score': [85, 90, 95]
}
df = pd.DataFrame(data)
```

**Expected Output:**
```
Original DataFrame saved to data.csv.

DataFrame read from data.csv:
      Name  Score
0    Alice     85
1      Bob     90
2  Charlie     95
```

---

## Problem 2: JSON Read/Write

**Description:**
1. Save the DataFrame from Problem 1 to a JSON file named `data.json` with `orient='records'`.
2. Read the JSON file back.
3. Print the read DataFrame.

**Expected Output:**
```
DataFrame saved to data.json.

DataFrame read from data.json:
      Name  Score
0    Alice     85
1      Bob     90
2  Charlie     95
```
