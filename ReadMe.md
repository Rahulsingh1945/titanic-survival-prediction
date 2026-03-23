# 🚢 Titanic Survival Prediction

## 📌 Problem Statement
Predict whether a passenger survived the Titanic disaster using machine learning models based on passenger data such as age, gender, class, and fare.

---

## 📊 Dataset
- Source: Kaggle Titanic Dataset  
- Training Data: `train.csv` (891 rows)  
- Test Data: `test.csv` (418 rows)

---

## ⚙️ Project Workflow

### 1. Data Cleaning
- Handled missing values in Age, Embarked, and Fare
- Dropped irrelevant features (e.g., Cabin due to excessive missing values)
- Converted categorical variables into numerical format

---

### 2. Exploratory Data Analysis (EDA)
- Analyzed survival distribution
- Compared survival rates across:
  - Gender
  - Passenger class
  - Age groups
- Visualized relationships using plots

---

### 3. Feature Engineering
- Encoded categorical features (Sex, Embarked)
- Created meaningful inputs for modeling
- Ensured data consistency between train and test sets

---

### 4. Model Building

#### Logistic Regression (Baseline)
- Simple and interpretable model
- Used to establish a performance baseline

#### Random Forest (Final Model)
- Captures non-linear relationships
- Handles feature interactions effectively
- Improved prediction performance over baseline

---


- Kaggle Score: .77


---

## 🛠️ Tools & Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## 🚀 Key Insights
- Female passengers had significantly higher survival rates
- First-class passengers were more likely to survive
- Higher fare correlated with increased survival probability
- Age showed mixed influence but younger passengers had slight advantage

---

## 📌 Conclusion
This project demonstrates a complete machine learning pipeline:
data preprocessing → analysis → feature engineering → model building → prediction.