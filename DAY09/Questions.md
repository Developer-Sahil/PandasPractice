# DAY 09 - Pandas Advanced Reshaping

## Problem 1: Pivot and Melt

**Description:**
Load the following "long" format DataFrame.
1. Pivot the table so that 'Date' is the index, 'City' is the columns, and 'Temperature' is the values.
2. Melt the pivoted DataFrame back to long format.

**Input:**
```python
data = {
    'Date': ['2023-01-01', '2023-01-01', '2023-01-02', '2023-01-02'],
    'City': ['New York', 'Los Angeles', 'New York', 'Los Angeles'],
    'Temperature': [32, 75, 30, 77]
}
df = pd.DataFrame(data)
```

**Expected Output:**
```
Pivoted DataFrame:
City        Los Angeles  New York
Date                             
2023-01-01           75        32
2023-01-02           77        30

Melted DataFrame:
         Date         City  Temperature
0  2023-01-01  Los Angeles           75
1  2023-01-02  Los Angeles           77
2  2023-01-01     New York           32
3  2023-01-02     New York           30
```

---

## Problem 2: Stack and Unstack

**Description:**
Load the following multi-index DataFrame.
1. Unstack the 'Subject' level to columns.
2. Stack the 'Subject' level back to rows.

**Input:**
```python
arrays = [
    ['Bar', 'Bar', 'Baz', 'Baz'],
    ['one', 'two', 'one', 'two']
]
tuples = list(zip(*arrays))
index = pd.MultiIndex.from_tuples(tuples, names=['first', 'second'])
df = pd.DataFrame({'A': [1, 2, 3, 4], 'B': [5, 6, 7, 8]}, index=index)
```

**Expected Output:**
```
Original MultiIndex DataFrame:
              A  B
first second      
Bar   one     1  5
      two     2  6
Baz   one     3  7
      two     4  8

Unstacked DataFrame (level='second'):
       A       B    
second one two one two
first                 
Bar      1   2   5   6
Baz      3   4   7   8

Stacked DataFrame:
              A  B
first second      
Bar   one     1  5
      two     2  6
Baz   one     3  7
      two     4  8
```
