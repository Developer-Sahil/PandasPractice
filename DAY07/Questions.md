# DAY 07 - Pandas String & Datetime Operations

## Problem 1: String Operations

**Description:**
Load the following DataFrame.
1. Convert the 'Name' column to uppercase.
2. Check if 'Name' contains the letter 'a' (case-insensitive).
3. Split the 'Email' column into 'Username' and 'Domain'.

**Input:**
```python
data = {
    'Name': ['Alice Smith', 'Bob Jones', 'Charlie Brown'],
    'Email': ['alice@example.com', 'bob@test.org', 'charlie@gmail.com']
}
df = pd.DataFrame(data)
```

**Expected Output:**
```
Uppercase Names:
0      ALICE SMITH
1        BOB JONES
2    CHARLIE BROWN
Name: Name, dtype: object

Contains 'a' (case-insensitive):
0     True
1    False
2     True
Name: Name, dtype: bool

DataFrame with split email:
            Name              Email Username       Domain
0    Alice Smith  alice@example.com    alice  example.com
1      Bob Jones       bob@test.org      bob     test.org
2  Charlie Brown  charlie@gmail.com  charlie    gmail.com
```

---

## Problem 2: Datetime Operations

**Description:**
Load the following DataFrame with date strings.
1. Convert the 'Date' column to datetime objects.
2. Extract the year, month name, and day of the week.
3. Filter rows where the date is in 2023.

**Input:**
```python
data = {
    'Event': ['A', 'B', 'C', 'D'],
    'Date': ['2023-01-15', '2022-12-31', '2023-05-20', '2021-10-10']
}
df = pd.DataFrame(data)
```

**Expected Output:**
```
DataFrame with extracted components:
  Event       Date  Year     Month  DayOfWeek
0     A 2023-01-15  2023   January     Sunday
1     B 2022-12-31  2022  December   Saturday
2     C 2023-05-20  2023       May   Saturday
3     D 2021-10-10  2021   October     Sunday

Events in 2023:
  Event       Date  Year    Month DayOfWeek
0     A 2023-01-15  2023  January    Sunday
2     C 2023-05-20  2023      May  Saturday
```
