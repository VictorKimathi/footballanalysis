
# ⚽ International Football Results Analysis

## 📌 Overview

This project explores historical international football match data using **Python (Pandas & Matplotlib)**.
The dataset spans from **1872 to 2026**, covering over **49,000 matches** played worldwide.

The goal is to extract insights such as:

* Most active teams
* Goal statistics
* Match trends over time

---

## 📂 Dataset

The dataset (`results.csv`) contains **49,071 rows** and **9 columns**:

| Column     | Description                        |
| ---------- | ---------------------------------- |
| date       | Match date                         |
| home_team  | Home team name                     |
| away_team  | Away team name                     |
| home_score | Goals scored by home team          |
| away_score | Goals scored by away team          |
| tournament | Competition type                   |
| city       | Match city                         |
| country    | Match country                      |
| neutral    | Whether match was at neutral venue |

---

## ⚙️ Setup

### 1. Install dependencies

```bash
pip install pandas matplotlib
```

### 2. Run the script

```python
import pandas as pd

df = pd.read_csv("results.csv")
print(df.head())
```

---

## 🔍 Analysis Performed

### 1. Dataset Exploration

* First match: **1872-11-30**
* Latest match: **2026-01-26**
* Total matches: **49,071**
* Unique countries: **269**

---

### 2. Most Frequent Home Team

```python
df["home_team"].mode()[0]
```

👉 Result: **Brazil**

---

### 3. Top 10 Home Teams by Frequency

```python
counts = df["home_team"].value_counts().head(10)
```

Visualization:

```python
import matplotlib.pyplot as plt

counts.plot(kind='bar', color='skyblue')
plt.title("Frequency of Countries")
plt.xlabel("Country")
plt.ylabel("Count")
plt.show()
```

---

### 4. Goal Analysis

#### ➤ Total Goals per Match

Created a new column:

```python
df["total_score"] = df["home_score"] + df["away_score"]
```

#### ➤ Average Goals per Match

```python
df["total_score"].mean()
```

👉 Result: **~2.94 goals per match**

---

### 5. Highest Scoring Match

```python
df.loc[df["total_score"].idxmax()]
```

👉 Result:

* **Australia 31 - 0 American Samoa**
* Total goals: **31**

---

### 6. Score Trends Over Time

```python
plt.plot(df["date"], df["home_score"], label="Home Score")
plt.plot(df["date"], df["away_score"], label="Away Score")

plt.title("Home vs Away Scores Over Time")
plt.xlabel("Date")
plt.ylabel("Score")
plt.legend()
plt.show()
```

---

## 🧠 Key Insights (First Principles View)

* A match = **two agents (teams) producing goals**
* Total score = **combined offensive output**
* Frequency of appearance ≈ **participation rate in global football**
* Average goals (~2.94) suggests:

  * Football is generally **low-scoring**
  * Extreme matches (like 31–0) are **rare outliers**

---

## 🚀 Possible Improvements

* Convert `date` to datetime for better time-series analysis
* Analyze:

  * Win/loss ratios
  * Team performance over decades
  * Tournament-specific trends
* Build predictive models (e.g., match outcome prediction)

---

## 📊 Technologies Used

* Python
* Pandas
* Matplotlib

---

## 📎 Conclusion

This project demonstrates how raw sports data can be transformed into meaningful insights using simple data analysis techniques. It also lays the foundation for more advanced analytics such as predictive modeling and trend analysis.

