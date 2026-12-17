# Data-analytics-

#  Student Mental Health Score Prediction

#  Project Overview

This project focuses on predicting a student's **Mental Health Score** using factors related to social media usage, study habits, sleep, physical activity, and stress levels.

Since the target variable is a continuous numerical score, this is formulated as a **regression problem**.

The project follows an end-to-end machine learning workflow, including data exploration, data cleaning, exploratory data analysis, preprocessing, model training, and model evaluation.

---

# Dataset

The dataset contains **5,000 student records and 13 features** covering:

# Demographics

* Age
* Gender
* Country
* Academic Level

# Social Media Usage

* Average Daily Usage Hours
* Daily Unlocks
* Most Used Platform
* Purpose of Use

# Lifestyle & Well-being

* Study Hours
* Physical Activity Hours
* Sleep Hours per Night
* Stress Level

# Target Variable

* **Mental Health Score**

The dataset contains no missing values, and duplicate records were also checked during the data-cleaning process.

---

# Exploratory Data Analysis

The project includes analysis of:

* Dataset structure and dimensions
* Descriptive statistics
* Missing values
* Duplicate records
* Numerical feature distributions
* Categorical feature distributions
* Correlation analysis
* Skewness and outlier analysis
* Relationship between features and Mental Health Score

---

#  Data Preprocessing

The preprocessing workflow includes:

* Data quality checks
* Handling unrealistic values
* Numerical feature preprocessing
* Categorical feature encoding
* Feature transformation using `ColumnTransformer`
* Train-test splitting

---

# Machine Learning

The project treats **Mental Health Score Prediction as a regression task**.

The following models were compared:

* Linear Regression
* Random Forest Regressor

Model performance was evaluated using:

* **R² Score**
* **Mean Absolute Error (MAE)**

# Model Performance

The best-performing model achieved:

* **R² Score: 0.88**
* **MAE: 0.35**

These results indicate that the selected model was able to explain a substantial portion of the variation in the target mental health score.

---

# Technologies Used

* Python
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Seaborn
* Google Colab
* Jupyter Notebook

---

```

---
