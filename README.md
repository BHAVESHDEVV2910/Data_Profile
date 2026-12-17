# 🧠 Customer Data Intelligence Lab
### Turning Raw Customer Data into Meaningful Business Insights with Python

<p align="center">
  <b>From Raw Data to Customer Intelligence</b>
</p>

---

## 🔍 01. The Mission — Understanding the Customer

Every customer interaction creates data. But raw data alone cannot explain customer behaviour.

**Customer Data Intelligence Lab** is a Python-based data analytics project designed to transform raw customer purchase records into meaningful analytical information.

The project follows a practical data analyst workflow, beginning with data acquisition and preparation, moving through data quality management, and finishing with exploratory data analysis and automated profiling.

The central idea is simple:

> Don't just collect customer data. Understand what the data is telling you.

## 🎯 02. Project Objectives

This project explores the following analytical goals:

- Acquire customer datasets from CSV and JSON formats.
- Understand customer data structures and statistical summaries.
- Identify missing values and improve data quality.
- Perform data imputation and categorical data conversion.
- Explore customer age, income, and purchasing distributions.
- Compare average purchases across gender categories.
- Investigate income differences across churn categories.
- Identify relationships between numerical variables.
- Generate automated customer data profiling.

## 🛠️ 03. The Technology Stack

| Technology | Role in the Project |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| JSON | JSON data processing |
| SQLite3 | Database connectivity library imported |
| Requests | HTTP library imported |
| YData Profiling | Automated data profiling |
| Jupyter Notebook | Interactive analysis |

## 🗺️ 04. The Analytical Journey

The project is organized into three major stages.

### Stage A — Data Acquisition

**Objective: Bring customer data into the analytical environment.**

The project loads data from two formats:

**CSV Data Acquisition**
```python
DF = pd.read_csv("Customer_Purchase_Data.csv")
```

**JSON Data Acquisition**
```python
with open("Customer_Purchase_Data.json", "r") as JSON_File:
    JSON = json.load(JSON_File)

DF_JSON = pd.DataFrame(JSON)
```

This stage introduces multiple data formats and prepares the datasets for exploration.

### Stage B — Data Understanding & Cleaning

**Objective: Improve the reliability and usability of customer data.**

The notebook uses:

- `head()` – Preview initial records.
- `tail()` – Inspect the last records.
- `info()` – Understand columns and data types.
- `describe()` – Review numerical statistics.
- `isnull().sum()` – Identify missing values.

**Missing Value Treatment**

The project applies different imputation techniques:

| Column | Cleaning Technique |
|---|---|
| Gender | Mode Imputation |
| Income | Mean Imputation |
| Average_Order_Value | Mean Imputation |

Example:

```python
DF["Gender"] = DF["Gender"].fillna(
    DF["Gender"].mode()[0]
)

DF["Income"] = DF["Income"].fillna(
    DF["Income"].mean()
)

DF["Average_Order_Value"] = DF["Average_Order_Value"].fillna(
    DF["Average_Order_Value"].
