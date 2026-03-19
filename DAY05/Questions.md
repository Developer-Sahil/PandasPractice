# DAY 05 - Pandas Aggregation & Grouping

## Problem 1: GroupBy and Aggregate

**Description:**
Load the following DataFrame.
1. Group by 'Team' and calculate the mean 'Score'.
2. Group by 'Team' and calculate the sum of 'Score' and the max 'Age'.

**Input:**
```python
data = {
    'Team': ['A', 'A', 'B', 'B', 'C', 'C'],
    'Name': ['Alice', 'Bob', 'Charlie', 'David', 'Eve', 'Frank'],
    'Age': [25, 30, 35, 40, 22, 28],
    'Score': [85, 90, 75, 80, 95, 88]
}
df = pd.DataFrame(data)
```

**Expected Output:**
```
Mean Score by Team:
Team
A    87.5
B    77.5
C    91.5
Name: Score, dtype: float64

Sum of Score and Max Age by Team:
      Score  Age
Team            
A       175   30
B       155   40
C       183   28
```

---

## Problem 2: Transform and Filter Groups

**Description:**
Using the same DataFrame:
1. Create a new column 'Team_Mean_Score' that contains the mean score of the team for each person (using `transform`).
2. Filter to show only rows where the person's score is greater than their team's mean score.

**Expected Output:**
```
DataFrame with Team Mean Score:
  Team     Name  Age  Score  Team_Mean_Score
0    A    Alice   25     85             87.5
1    A      Bob   30     90             87.5
2    B  Charlie   35     75             77.5
3    B    David   40     80             77.5
4    C      Eve   22     95             91.5
5    C    Frank   28     88             91.5

Players scoring above team average:
  Team   Name  Age  Score  Team_Mean_Score
1    A    Bob   30     90             87.5
3    B  David   40     80             77.5
4    C    Eve   22     95             91.5
```
