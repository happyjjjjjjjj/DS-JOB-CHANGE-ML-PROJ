# Employee Job Change Prediction using Machine Learning

## Project Overview

This project aims to predict whether an employee is likely to look for a new job based on their educational background, work experience, company details, and training information.

The project was built as part of my Machine Learning learning journey. Instead of only training a model, I focused on understanding the complete machine learning workflow from data preprocessing to model evaluation and interpretation.

---

## Objective

To build a machine learning model that predicts whether an employee is likely to change jobs using structured employee data.

---

## Dataset

The dataset contains information about employees, including:

* City
* City Development Index
* Gender
* Relevant Experience
* Education Level
* Major Discipline
* Experience
* Company Size
* Company Type
* Last New Job
* Training Hours
* Target Variable (Job Change)

---

## Project Workflow

### 1. Data Exploration

* Loaded the dataset using Pandas
* Explored data types
* Checked dataset dimensions
* Identified missing values
* Analyzed categorical and numerical features

---

### 2. Data Preprocessing

Performed several preprocessing techniques including:

* Missing Value Analysis
* Complete Case Analysis (CCA)
* Handling Missing Values
* Frequency Encoding
* One-Hot Encoding
* Label Encoding (where appropriate)
* Feature Engineering

---

### 3. Feature Engineering

Created additional useful features such as:

* City Frequency Encoding (`city_freq`)
* Missing value indicators for selected columns

These features helped improve the model's learning capability.

---

### 4. Model Building

The dataset was divided into training and testing sets.

The model was trained using:

* Random Forest Classifier

---

### 5. Model Evaluation

The model was evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report
* Precision
* Recall
* F1-Score

---

### 6. Feature Importance

Random Forest Feature Importance was used to understand which features contributed the most towards prediction.

Some of the most important features included:

* City Development Index
* Company Size
* City Frequency
* Company Type
* Experience
* Training Hours
* Education Level

This helped interpret the model instead of treating it as a complete black box.

---

## Libraries Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

## Project Structure

```
Employee-Job-Change-Prediction/

│── data/
│── notebooks/
│── images/
│── README.md
│── requirements.txt
│── .gitignore
```

---

## Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Missing Value Handling
* Feature Engineering
* Categorical Encoding
* Machine Learning Pipeline
* Random Forest Classification
* Model Evaluation
* Feature Importance Analysis
* Git & GitHub

---

## Future Improvements

Some improvements I plan to make in the future:

* Hyperparameter Tuning using GridSearchCV
* Cross Validation
* Feature Selection
* Compare Multiple Models
* SHAP Feature Importance
* Build an End-to-End Pipeline
* Deploy the model using Flask/FastAPI

---

## Learning Outcome

This project helped me understand the practical implementation of several important Machine Learning concepts including data preprocessing, feature engineering, model training, evaluation, and model interpretation.

Rather than only achieving a high accuracy, my primary goal was to build a strong understanding of the complete machine learning workflow.

---

## Connect

I am currently learning Machine Learning and continuously building projects to strengthen my understanding of Data Science and Artificial Intelligence.

Feedback and suggestions are always welcome!
