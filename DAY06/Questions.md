# DAY 06 - Pandas Merging and Joining

## Problem 1: Concatenating DataFrames

**Description:**
Load the following two DataFrames.
1. Concatenate them vertically (stacking one on top of the other).
2. Concatenate them horizontally (side by side).

**Input:**
```python
df1 = pd.DataFrame({
    'A': ['A0', 'A1'],
    'B': ['B0', 'B1']
})

df2 = pd.DataFrame({
    'A': ['A2', 'A3'],
    'B': ['B2', 'B3']
})
```

**Expected Output:**
```
Vertical Concatenation:
    A   B
0  A0  B0
1  A1  B1
0  A2  B2
1  A3  B3

Horizontal Concatenation:
    A   B   A   B
0  A0  B0  A2  B2
1  A1  B1  A3  B3
```

---

## Problem 2: Merging DataFrames

**Description:**
Load the following two DataFrames.
1. Perform an inner merge on 'key'.
2. Perform a left merge on 'key'.

**Input:**
```python
left = pd.DataFrame({
    'key': ['K0', 'K1', 'K2', 'K3'],
    'A': ['A0', 'A1', 'A2', 'A3'],
    'B': ['B0', 'B1', 'B2', 'B3']
})

right = pd.DataFrame({
    'key': ['K0', 'K1', 'K2', 'K4'],
    'C': ['C0', 'C1', 'C2', 'C4'],
    'D': ['D0', 'D1', 'D2', 'D4']
})
```

**Expected Output:**
```
Inner Merge:
  key   A   B   C   D
0  K0  A0  B0  C0  D0
1  K1  A1  B1  C1  D1
2  K2  A2  B2  C2  D2

Left Merge:
  key   A   B    C    D
0  K0  A0  B0   C0   D0
1  K1  A1  B1   C1   D1
2  K2  A2  B2   C2   D2
3  K3  A3  B3  NaN  NaN
```
