# Telco Customer Churn - Big Data Project

An end-to-end workflow that takes one dataset from exploratory analysis in Python all the way to a machine learning model in PySpark.

**The question:** a telecom company has customer records. Which customers are about to leave, and what does their data say about why?

**The answer the project builds toward:** a churn classifier, trained and evaluated on the same data the analysis describes.

---

## Dataset

**Telco Customer Churn** (IBM sample data, also on Kaggle).

| | |
|---|---|
| Rows | 7,043 |
| Columns | 21 |
| Target | `Churn` (Yes / No) |
| Churn rate | 26.5% (1,869 of 7,043) |

Why this dataset suits the project:

- `TotalCharges` is stored as text with blank values, so handling missing values is a real step, not a formality.
- Categorical columns (`Contract`, `InternetService`, `PaymentMethod`) work for `groupBy`, RDD aggregation and SQL.
- Numeric columns (`tenure`, `MonthlyCharges`, `TotalCharges`) work for descriptive statistics and feature vectors.
- The target is binary, so it maps cleanly onto a classification task in Spark ML.

---

## Project parts

### 1. Python Analysis
Load the data with Pandas, inspect records, dimensions and column types. Handle the missing values in `TotalCharges`. Select and filter records, group and sort. Compute descriptive statistics with both Pandas and NumPy. Produce at least two charts with Matplotlib or Seaborn.

### 2. RDDs
Start Spark and build an RDD from the data. Apply `map()`, `filter()`, a `reduceByKey()` aggregation and `flatMap()` where it fits. Run actions such as `count()` and `take()`. Cache an RDD that is used more than once, and show lazy evaluation in action.

### 3. Spark SQL
Create a Spark DataFrame and inspect its schema. Use `select`, `filter` and `aggregate` through the DataFrame API. Register a temporary view and run at least three SQL queries that include filtering, grouping and aggregation.

### 4. Spark ML
Build a classification model for `Churn`. Assemble feature vectors and encode the categorical columns. Build a `Pipeline` with the appropriate `Transformer`s and an `Estimator`, and fit it on the training data. Use the fitted `PipelineModel` to `transform()` held-out data, then evaluate and interpret the results.

---

## Repository structure

```
Telco_Customer_Churn_Project/
├── 01_Python_Analysis.ipynb     Part 1 - Python Analysis
├── data/
│   └── Telco-Customer-Churn.csv The dataset
└── README.md
```

The notebooks for Parts 2 to 4 are added to the same repository as they are completed.

---

## How to run

1. Clone the repository or download it as a ZIP.
2. Open `01_Python_Analysis.ipynb` in Google Colab or Jupyter Notebook.
3. Run the cells from top to bottom. The notebook reads the CSV from `data/Telco-Customer-Churn.csv`.

For Parts 2 to 4, install PySpark in the same environment before running.

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
pyspark
```

---
