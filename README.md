# Pandas Practice Questions

Welcome to **Pandas101**, a repository dedicated to mastering the Pandas library through daily practice problems and hands-on coding. This repository is structured to take you from the basics of Pandas to advanced data manipulation and visualization techniques.

---

## 📂 Repository Structure

The repository is organized into daily folders, each covering a specific theme in Pandas:

| Day | Topic | Contents |
| :-- | :--- | :--- |
| **DAY 01** | [Pandas Basics: Series & DataFrame Creation](./DAY01/Questions.md) | Series, DataFrames, Basic Inspection |
| **DAY 02** | [Pandas Selection & Indexing](./DAY02/Questions.md) | Loc, Iloc, Slicing, Boolean Indexing |
| **DAY 03** | [Pandas Data Cleaning](./DAY03/Questions.md) | Handling Missing Values, Renaming Columns, Types |
| **DAY 04** | [Pandas Filtering & Sorting](./DAY04/Questions.md) | Filtering based on conditions, Sorting |
| **DAY 05** | [Pandas Aggregation & Grouping](./DAY05/Questions.md) | `groupby()`, `agg()`, Summary Statistics |
| **DAY 06** | [Pandas Merging and Joining](./DAY06/Questions.md) | `merge()`, `concat()`, `join()` |
| **DAY 07** | [Pandas String & Datetime Operations](./DAY07/Questions.md) | `.str` and `.dt` accessors, Formatting |
| **DAY 08** | [Pandas File I/O](./DAY08/Questions.md) | Reading/Writing CSV, Excel, JSON etc. |
| **DAY 09** | [Pandas Advanced Reshaping](./DAY09/Questions.md) | `pivot()`, `pivot_table()`, `melt()` |
| **DAY 10** | [Pandas Plotting & Visualization](./DAY10/Questions.md) | Built-in plotting with Matplotlib/Seaborn integration |

---

## 🚀 How to Use This Repository

Each day's folder contains two main files:
1.  **`Questions.md`**: Includes problem descriptions, sample inputs, and expected outputs.
2.  **`Solution.py`**: Contains the Python code to solve the daily questions.

### Workflow:
1.  Navigate to the folder for the day you want to practice (e.g., `cd DAY01`).
2.  Open `Questions.md` and read the problems.
3.  Attempt to solve the problems in your own script or modify the `Solution.py` file.
4.  Run the solution to verify it matches the expected output:
    ```bash
    python Solution.py
    ```

---

## 🛠 Installation & Setup

To get started, clone the repository and set up a virtual environment:

1.  **Clone the Repo**:
    ```bash
    git clone https://github.com/your-username/PandasPractice.git
    cd PandasPractice
    ```

2.  **Create and Activate Virtual Environment**:
    *   **Windows**:
        ```bash
        python -m venv venv
        venv\Scripts\activate
        ```
    *   **Mac/Linux**:
        ```bash
        python3 -m venv venv
        source venv/bin/activate
        ```

3.  **Install Dependencies**:
    ```bash
    pip install pandas numpy matplotlib seaborn openpyxl
    ```

---

## 📈 Learning Goals

- Master core Pandas data structures (Series, DataFrame).
- Perform complex data cleaning and transformation tasks.
- Aggregate and summarize large datasets efficiently.
- Combine multiple sources of data.
- Visualize data trends directly within the Pandas workflow.

Happy Coding! 🐼
