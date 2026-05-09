# Boston_Housing_CIBM
# Boston Housing Data Analysis & Statistical Modeling

## Project Overview

This project presents a complete statistical analysis and exploratory data analysis (EDA) of the famous **Boston Housing Dataset** using Python.

The notebook explores relationships between housing prices and socioeconomic/environmental variables through:

* Data visualization
* Statistical hypothesis testing
* Correlation analysis
* Linear regression modeling
* Interpretation of statistical results

The goal of this project is to demonstrate practical data analysis skills using real-world housing data and apply fundamental statistical techniques commonly used in Data Science and Machine Learning.

---

# Dataset Information

The dataset contains information collected by the U.S Census Service concerning housing in the Boston area.

### Main Variables Used

| Variable | Description                                                         |
| -------- | ------------------------------------------------------------------- |
| MEDV     | Median value of owner-occupied homes                                |
| CHAS     | Charles River dummy variable (1 if tract bounds river; 0 otherwise) |
| AGE      | Proportion of owner-occupied units built prior to 1940              |
| NOX      | Nitric oxide concentration                                          |
| INDUS    | Proportion of non-retail business acres                             |
| DIS      | Weighted distance to employment centers                             |

---

# Technologies & Libraries

This project was developed using:

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* StatsModels

---

# Project Tasks & Analysis

## 1. MEDV Distribution Analysis

* Generated a boxplot for the variable `MEDV`
* Identified distribution behavior and outliers
* Interpreted central tendency and spread

### Key Insight

The housing price distribution is slightly right-skewed with multiple high-value outliers.

---

## 2. CHAS Variable Distribution

* Created a bar plot for homes bounded by the Charles River
* Analyzed class imbalance

### Key Insight

Most homes are not bounded by the Charles River.

---

## 3. MEDV vs AGE Groups

* Discretized AGE into groups:

  * ≤35 years
  * 35–70 years
  * > 70 years
* Compared MEDV distributions using boxplots

### Key Insight

Newer homes generally show higher median values compared to older homes.

---

## 4. NOX vs INDUS Relationship

* Built a scatter plot to evaluate correlation
* Investigated industrialization impact on pollution

### Key Insight

A strong positive relationship exists between industrial areas and nitric oxide concentration.

---

## 5. AGE Histogram Analysis

* Generated histogram for AGE variable
* Evaluated skewness and distribution shape

### Key Insight

The distribution is negatively skewed, indicating many homes are older properties.

---

## 6. Independent Samples T-Test

### Research Question

Is there a statistically significant difference in housing prices (`MEDV`) between homes bounded and not bounded by the Charles River?

### Result

The test evaluated differences in mean housing values between the two groups.

---

## 7. ANOVA Test

### Research Question

Is there a significant difference in `MEDV` across AGE categories?

### Result

ANOVA was used to compare mean housing prices among multiple age groups.

---

## 8. Pearson Correlation Analysis

### Variables

* NOX
* INDUS

### Result

A statistically significant positive correlation was identified.

---

## 9. Linear Regression Model

### Objective

Evaluate the impact of `DIS` on `MEDV`.

### Model

Simple Linear Regression

### Key Insight

Distance to employment centers showed a statistically significant positive relationship with median housing value.

---

# Statistical Concepts Applied

This project demonstrates practical applications of:

* Exploratory Data Analysis (EDA)
* Data Visualization
* Hypothesis Testing
* T-Test
* ANOVA
* Pearson Correlation
* Linear Regression
* Statistical Interpretation

---

# Repository Structure

```bash
├── Boston_Housing_Final_Assignment_CarlosPalacios.ipynb
├── README.md
```

---

# How to Run the Project

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

## 2. Navigate to the Project Folder

```bash
cd your-repository-name
```

## 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
```

## 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

---

# Sample Visualizations

The notebook includes:

* Boxplots
* Histograms
* Scatter plots
* Bar charts
* Statistical outputs
* Regression summaries

---

# Learning Outcomes

Through this project, the following skills were strengthened:

* Data cleaning and preparation
* Exploratory data analysis
* Statistical reasoning
* Data visualization best practices
* Interpretation of statistical tests
* Regression modeling
* Communicating analytical insights

---

# Academic Context

This project was completed as part of a Data Science / Statistics learning assignment focused on applying statistical analysis techniques using Python.

---

# Author

## Carlos Palacios

Data Science • Artificial Intelligence • Programming

---

# If You Found This Project Useful

Feel free to:

* Star the repository
* Fork the project
* Connect and collaborate

---

# License

This project is for educational and portfolio purposes.
