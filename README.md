Titanic Survival Prediction

📌 Project Overview

This project aims to predict whether a passenger survived the Titanic disaster using Machine Learning classification techniques.

The project explores passenger data, performs data preprocessing and exploratory data analysis (EDA), and builds a Logistic Regression model to predict survival.

🎯 Project Objective

To identify patterns and factors that influenced passenger survival and build a classification model using Python.

📊 Dataset Description

The dataset contains 891 passenger records and 10 columns, including:

* PassengerId
* Survived (Target Variable)
* Pclass
* Name
* Sex
* Age
* SibSp
* Parch
* Ticket
* Fare

The target variable is Survived:

* 0 = Did not survive
* 1 = Survived

🔍 Exploratory Data Analysis (EDA)

The analysis explored:

* Passenger distribution by ticket class.
* Survival distribution.
* Passenger gender distribution.
* Fare distribution.
* Survival rates by gender and passenger class.
* Survival rates among children and adults.

Key Findings

* Out of 891 passengers, 342 survived (approximately 38%).
* Female passengers had a survival rate of approximately 74%.
* Male passengers had a survival rate of approximately 19%.
* First-class passengers had a survival rate of approximately 63%.
* Third-class passengers had a survival rate of approximately 24%.
* Children had a survival rate of approximately 54%.

🛠️ Data Preprocessing

The following preprocessing steps were performed:

* Handled missing Age values using median imputation.
* Encoded the Sex column into numerical values (male = 0, female = 1).
* Selected relevant features for model training.

🤖 Model Building

Algorithm: Logistic Regression

Two feature sets were tested:

Experiment 1:

* Sex
* Pclass

Accuracy: 78.21%

Experiment 2:

* Sex
* Pclass
* Age
* Fare
* SibSp
* Parch

Accuracy: 81.01%

The dataset was split into:

* 80% Training data
* 20% Testing data

random_state = 42

📈 Model Evaluation

The final Logistic Regression model achieved:

Accuracy: 81.01%

Adding more passenger features improved the model’s accuracy compared with using only Sex and Pclass.

💻 Technologies & Libraries

* Python
* Jupyter Notebook
* Pandas
* Matplotlib
* Scikit-learn

📁 Project Structure

Titanic-ML/
│
├── Titanic_ML.ipynb
├── train-selected-columns.csv
└── README.md

🚀 Conclusion

This project demonstrates a basic Machine Learning classification workflow, including data exploration, preprocessing, model training, and evaluation.

Logistic Regression achieved an accuracy of approximately 81% in predicting Titanic passenger survival.

⸻

Project Type: Machine Learning – Classification
Algorithm: Logistic Regression
