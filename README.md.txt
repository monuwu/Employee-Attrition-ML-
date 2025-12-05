# Employee Attrition Prediction using Machine Learning

## Project Overview

This project aims to predict whether an employee is likely to leave the organization (`LeaveOrNot`) using historical employee data. The goal is to help HR and management take proactive measures to reduce attrition.

---

## Dataset

The dataset (`Employee.csv`) contains 4,653 records and 9 columns:

| Column                    | Description                                         |
| ------------------------- | --------------------------------------------------- |
| Education                 | Employee education level (Bachelors, Masters)       |
| JoiningYear               | Year the employee joined the organization           |
| City                      | Employee city                                       |
| PaymentTier               | Employee salary tier (1, 2, 3)                      |
| Age                       | Employee age                                        |
| Gender                    | Employee gender                                     |
| EverBenched               | Whether the employee has ever been benched (Yes/No) |
| ExperienceInCurrentDomain | Years of experience in current domain               |
| LeaveOrNot                | Target variable (0 = Stayed, 1 = Left)              |

---

## Project Steps

1. **Data Loading**
   Loaded the dataset using Pandas and checked for missing values.

2. **Data Preprocessing**

   * Split columns into categorical (`Education`, `City`, `Gender`, `EverBenched`) and numerical (`JoiningYear`, `PaymentTier`, `Age`, `ExperienceInCurrentDomain`) features.
   * Categorical features encoded using OneHotEncoder.
   * Numerical features scaled using StandardScaler.

3. **Train/Test Split**

   * Split the dataset into training and testing sets (e.g., 80/20 split).

4. **Model Building**

   * Random Forest Classifier was used for prediction.
   * Built using a **Pipeline** integrating preprocessing and classifier.

5. **Model Evaluation**

   * Evaluated using accuracy score and classification report.
   * Performance metrics indicate how well the model predicts employee attrition.

6. **Model Saving**

   * The trained model is saved as `employee_model.pkl` for future use.

---

## How to Run

1. Clone or download this repository.
2. Open `project1.ipynb` in Jupyter Notebook.
3. Install required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

4. Run all cells in the notebook.
5. To use the saved model:

```python
import pickle

model = pickle.load(open("employee_model.pkl", "rb"))
# Example usage
# model.predict(new_data)
```

---

## Folder Structure

```
EmployeeAttritionML/
│── DA/
│    └── Employee.csv
│── project1.ipynb
│── employee_model.pkl
│── README.md
```

---

## Optional Improvements

* Try different classifiers (Logistic Regression, XGBoost, etc.).
* Add feature importance visualization.
* Build a Streamlit app for interactive predictions.

---

## Author

Monica
Bangalore, India

```

