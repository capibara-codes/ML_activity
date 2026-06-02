# 📘 Simple Linear Regression Mini Project

## 📌 Project Overview

This project demonstrates the implementation of **Simple Linear Regression** to predict a student's **exam score** based on the number of **hours studied per day**.

It is developed as part of the **Machine Learning Theory coursework** for **M.Sc. Data Science (Semester II)**.

---

# 🎯 Objective

The main objectives of this project are to:

* Understand the relationship between study hours and exam performance
* Build a predictive model using **Simple Linear Regression**
* Analyze and visualize data using EDA techniques
* Evaluate model performance using regression metrics

---

# 🧠 Machine Learning Concept Used

## Simple Linear Regression

Simple Linear Regression is a supervised machine learning algorithm used to model the relationship between two variables:

* **Independent Variable (X):** Hours Studied
* **Dependent Variable (y):** Exam Score

### Mathematical Equation

[
y = \beta_0 + \beta_1X + \epsilon
]

Where:

* ( y ) = Predicted exam score
* ( \beta_0 ) = Intercept
* ( \beta_1 ) = Slope coefficient
* ( X ) = Hours studied
* ( \epsilon ) = Error term

---

# 📂 Dataset Information

* **Dataset Type:** Synthetic dataset generated using NumPy
* **Total Records:** 100 students

## Dataset Features

| Column Name     | Description                      |
| --------------- | -------------------------------- |
| `hours_studied` | Number of hours studied per day  |
| `exam_score`    | Exam score obtained (out of 100) |

---

# 🛠️ Technologies & Libraries Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

# 🔄 Project Workflow

## 1. Data Generation

* Created a synthetic dataset using NumPy
* Generated realistic study-hour and exam-score values

## 2. Data Exploration

* Checked dataset structure and summary statistics
* Verified missing values and duplicate records

## 3. Exploratory Data Analysis (EDA)

* Distribution plots
* Scatter plots
* Correlation analysis
* Boxplots for outlier detection

## 4. Data Preprocessing

* Feature and target variable separation
* Train-test split (80:20 ratio)

## 5. Model Building

* Implemented `LinearRegression` using Scikit-learn
* Trained the model on training data

## 6. Model Evaluation

Evaluated model performance using:

* R² Score
* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)

---

# 📊 Results & Insights

* A strong positive linear relationship was observed between study hours and exam scores.
* The regression model successfully predicts student performance with good accuracy.
* Students who study more hours generally achieve higher exam scores.

---

# 📈 Sample Visualizations

The project includes:

* Scatter plot showing relationship between study hours and scores
* Regression line visualization
* Distribution plots
* Boxplots for outlier analysis

---

# 🚀 How to Run the Project

## Step 1: Clone the Repository

```bash
git clone https://github.com/tashfairbelim/simple-linear-regression.git
```

## Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Step 3: Run the Jupyter Notebook

Open the notebook file in Jupyter Notebook or VS Code and run all cells.

```bash
Simple_Linear_Regression_MiniProject.ipynb
```

---

# ✅ Conclusion

This project demonstrates how **Simple Linear Regression** can effectively model the relationship between study hours and exam scores. The model provides reliable predictions and confirms a strong positive correlation between the two variables.

The project also strengthens understanding of:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Regression modeling
* Model evaluation techniques

---

# 👩‍💻 Author

**Priyanka Mali**
M.Sc. Data Science Student
Aspiring Data Engineer & Machine Learning Enthusiast
