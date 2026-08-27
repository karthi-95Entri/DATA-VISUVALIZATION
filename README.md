# 🚕 Taxi Data Visualization & Analysis

## 📌 Project Overview

This project focuses on **Exploratory Data Analysis (EDA) and Data Visualization** using the Seaborn **Taxis dataset**.

The project demonstrates how Python can be used to load a dataset, identify and handle missing values, explore numerical and categorical variables, and create different types of visualizations to understand patterns and relationships within taxi trip data.

The analysis was completed using **Python, Pandas, Matplotlib, and Seaborn**.

---

## 🎯 Objectives

The main objectives of this project are:

* Load and explore the Taxis dataset.
* Identify missing values in the dataset.
* Separate numerical and categorical columns.
* Handle missing values using appropriate techniques.
* Visualize taxi trip information using different charts.
* Understand relationships between distance, fare, tips, and total trip cost.
* Analyze payment methods and pickup boroughs.
* Explore correlations between numerical variables.
* Develop practical Data Visualization and EDA skills.

---

## 📊 Dataset

The project uses the built-in **Taxis dataset available through Seaborn**.

The dataset contains **6,433 taxi trips** and includes information such as:

| Column            | Description                 |
| ----------------- | --------------------------- |
| `pickup`          | Taxi pickup date and time   |
| `dropoff`         | Taxi drop-off date and time |
| `passengers`      | Number of passengers        |
| `distance`        | Trip distance               |
| `fare`            | Taxi fare                   |
| `tip`             | Tip amount                  |
| `tolls`           | Toll amount                 |
| `total`           | Total trip cost             |
| `color`           | Taxi color                  |
| `payment`         | Payment method              |
| `pickup_zone`     | Pickup location/zone        |
| `dropoff_zone`    | Drop-off location/zone      |
| `pickup_borough`  | Pickup borough              |
| `dropoff_borough` | Drop-off borough            |

The dataset contains numerical variables such as `passengers`, `distance`, `fare`, `tip`, `tolls`, and `total`, along with categorical variables such as `color`, `payment`, pickup/drop-off zones, and boroughs.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Google Colab / Jupyter Notebook**

---

## 🔍 Data Cleaning

### Missing Value Analysis

The project first checks for missing values in every column.

Missing values were identified in:

* `payment`
* `pickup_zone`
* `dropoff_zone`
* `pickup_borough`
* `dropoff_borough`

The numerical columns did not contain missing values in the initial dataset.

### Method 1 — Imputation

For numerical columns, missing values were replaced using the **median**.

For categorical columns, missing values were replaced using the **mode**.

This resulted in zero missing values across the dataset.

### Method 2 — Removing Missing Rows

The project also demonstrates another approach where rows containing missing values in the critical columns are removed using `dropna()`.

After removing those rows, no missing values remained.

---

# 📈 Data Visualizations

The project contains several visualizations using **Matplotlib, Pandas Plot, and Seaborn**.

## 1. Line Chart — Fare Over Time

A line chart is used to visualize how taxi fare changes over pickup time.

**X-axis:** Pickup Time
**Y-axis:** Fare

This helps identify variations in fare amounts over time.

---

## 2. Bar Chart — Total Fare by Pickup Borough

A bar chart is used to calculate and compare the **total fare generated from different pickup boroughs**.

This provides a simple comparison of fare contribution across boroughs.

---

## 3. Pie Chart — Trips by Payment Method

The pie chart shows the distribution of taxi trips based on payment method.

The project uses:

* Cash
* Credit Card

This visualization helps understand the proportion of trips made using each payment method.

---

## 4. Histogram — Distribution of Trip Distance

A histogram is used to visualize the distribution of taxi trip distances.

**X-axis:** Distance
**Y-axis:** Number of Trips

This helps understand which trip distances occur most frequently.

---

## 5. Box Plot — Tip Amount by Pickup Borough

A box plot compares the distribution of tip amounts across pickup boroughs.

It can help identify:

* Median tip values
* Spread of tips
* Variation between boroughs
* Potential outliers

---

# 📊 Seaborn Visualizations

The project also uses Seaborn to create additional visualizations.

## 6. Count Plot — Number of Trips by Pickup Borough

A count plot displays the number of taxi trips originating from each pickup borough.

This helps identify which boroughs have higher taxi trip activity.

---

## 7. Scatter Plot — Distance vs Fare

The scatter plot examines the relationship between:

**Distance → Fare**

Pickup borough is used as the hue/category.

This visualization helps investigate whether longer taxi trips generally result in higher fares.

---

## 8. Correlation Heatmap

A correlation heatmap is created using:

* `distance`
* `fare`
* `tip`
* `tolls`
* `total`

The correlation matrix helps identify the strength and direction of relationships between numerical variables.

---

## 9. Pair Plot

A pair plot is created to explore pairwise relationships between:

* Distance
* Fare
* Tip
* Total

The visualization also uses `pickup_zone` as the grouping variable.

This provides a broader view of relationships and distributions between multiple variables.

---

## 10. Violin Plot — Fare by Payment Method

A violin plot compares fare distributions between different payment methods.

**X-axis:** Payment Method
**Y-axis:** Fare

It provides information about the distribution, spread, and density of fare values.

---

# 💡 Key Learning Outcomes

Through this project, I learned how to:

* Load datasets using Seaborn.
* Explore datasets using Pandas.
* Identify missing values.
* Work with numerical and categorical columns.
* Apply median and mode-based missing-value treatment.
* Remove rows containing missing values.
* Create different types of charts.
* Use Matplotlib for basic visualizations.
* Use Pandas plotting functionality.
* Use Seaborn for advanced statistical visualizations.
* Analyze relationships between variables.
* Interpret correlation matrices and heatmaps.
* Perform basic exploratory data analysis.

---

# 📁 Project Structure

```text
Taxi-Data-Visualization/
│
├── DATA VISULIATION ASSIGNMENT 4.ipynb
│
└── README.md
```

---

# ▶️ How to Run the Project

### 1. Clone or download the project

Download the repository to your computer.

### 2. Install required libraries

```bash
pip install pandas matplotlib seaborn
```

### 3. Open the notebook

Open:

```text
DATA VISULIATION ASSIGNMENT 4.ipynb
```

using **Jupyter Notebook, JupyterLab, or Google Colab**.

### 4. Run the cells

Execute the notebook cells sequentially to reproduce the analysis and visualizations.

---

# 📌 Conclusion

This project demonstrates a complete introductory workflow for **data visualization and exploratory data analysis** using a real-world-style taxi dataset.

The analysis begins with dataset loading and missing-value investigation, followed by data cleaning and a variety of visualizations. The different charts provide multiple perspectives on taxi fares, trip distances, tips, payment methods, pickup locations, and relationships between numerical variables.

This project helped strengthen practical skills in **Python, Pandas, Matplotlib, Seaborn, data cleaning, exploratory analysis, and data visualization**.

---

## 👨‍💻 Author

**Karthikeyan P**

Aspiring Data Scientist

### Skills Demonstrated

`Python` • `Pandas` • `Matplotlib` • `Seaborn` • `EDA` • `Data Cleaning` • `Data Visualization`

---

⭐ If you find this project useful, feel free to explore the notebook and visualizations.
