📊 EDA_process_Mini_Project

This project presents a complete Exploratory Data Analysis (EDA) workflow on a retail sales dataset. It combines data understanding, data cleaning, missing value and outlier treatment, and univariate & bivariate analysis to uncover meaningful business insights and prepare the data for deeper analysis.

🎯 Objective

To understand the dataset, identify and resolve data quality issues, and analyze individual variables and their relationships using a structured EDA approach before advanced analysis or modeling.

📂 Dataset Overview

* Rows represent individual customer orders

* Columns include customer details, product information, pricing, discounts, and transaction outcomes

🔍 EDA Steps Performed

* Imported essential Python libraries (Pandas, NumPy, Seaborn, Matplotlib)

* Loaded and inspected the dataset using:

  * Head, tail, and random samples

  * Dataset shape and column structure

* Verified column data types and corrected inconsistencies (e.g., date columns)

* Generated statistical summaries for numerical and categorical features

* Identified missing values using counts, percentages, and visual heatmaps

* Dropped unnecessary columns with missing values

* Detected outliers using boxplots and the IQR method

* Treated extreme sales values using capping to reduce distortion

* Performed univariate analysis to study individual variable behavior

* Conducted bivariate analysis to explore relationships between variables

* Analyzed the impact of discounts, regions, and product categories on sales and profit

📌 Key Insights

* Sales distribution is right-skewed, indicating most orders are low-to-medium value

* Sales and profit exhibit a positive correlation, with higher variability at larger sales values

* High discounts often lead to reduced or negative profits

* Certain regions consistently generate higher average profits