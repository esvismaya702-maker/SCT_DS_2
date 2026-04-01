
https://github.com/user-attachments/assets/fc9981c0-381f-4494-8f99-27e2a2b49c84
##  Titanic Dataset: Data Cleaning & Exploratory Data Analysis

###  Project Overview

This project was completed as part of the **SkillCraft Technology Internship (Task 02)**.
It focuses on analyzing the Titanic passenger dataset to uncover patterns and factors that influenced survival during the disaster.



##  Key Objectives

* Perform **data cleaning** (handling missing values, duplicates, and outliers)
* Conduct **Exploratory Data Analysis (EDA)** to understand relationships between variables
* Extract **statistical insights** about passenger demographics and survival trends



##  Tools & Technologies

* **Python 3.x**
* **Pandas** – Data manipulation and preprocessing
* **Seaborn & Matplotlib** – Data visualization
* **SciPy** – Statistical analysis (including Q-Q plots)



##  Project Workflow

###  Data Preprocessing

* Handled missing values in:

  * **Age** → Median imputation
  * **Cabin** → Treated as missing/unknown
  * **Embarked** → Filled with mode
* Checked and removed duplicates
* Identified and handled outliers

###  Univariate Analysis

* Distribution of **Survived vs Non-Survived**
* Count of passengers across **Pclass categories**
* Basic statistical summaries

###  Bivariate & Multivariate Analysis

* Relationship between:

  * **Sex vs Survival**
  * **Pclass vs Survival**
  * **Sex + Pclass vs Survival**
* **Age vs Survival** using box plots
* Visualization of interactions using heatmaps and grouped plots

###  Statistical Profiling

* Used **groupby() operations** to:

  * Compute average fare by survival status
  * Identify age distribution across groups
  * Compare survival trends across categories



##  Key Insights & Conclusions

* **Class Matters:**
  Socio-economic status (**Pclass**) strongly influenced survival chances.

* **Gender Bias:**
  Females had significantly higher survival rates compared to males.

* **Economic Advantage:**
  Higher ticket fares showed a positive correlation with survival probability.



##  Repository Structure

```
├── SCT_DS_2.ipynb        # Main Jupyter Notebook 
├── titanic.csv              # Titanic dataset files 
```



##  What I Learned

* Practical data cleaning techniques in real-world datasets
* Performing structured **EDA for meaningful insights**
* Using visualization tools effectively to tell a story with data
* Applying statistical thinking in data analysis

## Project Demo

[Click here to watch the video]https://github.com/user-attachments/assets/016d6a60-33c1-4744-ba10-4da857abf721




