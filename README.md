\# Titanic Survival Prediction



\## Project Overview



This project predicts whether a passenger survived the Titanic disaster using machine learning classification algorithms.



The model uses passenger information such as age, gender, passenger class, fare, family details, and cabin availability to make predictions.



\## Dataset



Dataset used:

Titanic Survival Dataset from Kaggle



\## Objective



\* Predict passenger survival status.

\* Perform feature engineering.

\* Handle missing values.

\* Encode categorical features.

\* Train a machine learning classification model.

\* Explain model predictions using feature importance.



\## Feature Engineering



The following new features were created:



\### 1. Title Extraction



Extracted passenger titles from names:



\* Mr

\* Mrs

\* Miss

\* Master

\* Rare titles



\### 2. Family Size



Created a new feature:



Family Size = SibSp + Parch + 1



\### 3. Cabin Presence



Created a binary feature:



\* 1 → Cabin information available

\* 0 → Cabin information missing



\## Data Preprocessing



Steps performed:



\* Filled missing Age values using median.

\* Filled missing Embarked values using mode.

\* Converted categorical variables into numerical format using encoding.



\## Machine Learning Model



Algorithm used:



\*\*Random Forest Classifier\*\*



The model was trained using the processed Titanic dataset.



\## Model Evaluation



Evaluation metrics used:



\* Accuracy Score

\* Classification Report

\* Confusion Matrix



\## Inference Example



Example prediction:



Input passenger details are provided to the trained model.



Output:



```

Passenger Did Not Survive

```



or



```

Passenger Survived

```



\## Explainability



Feature importance from the Random Forest model was used to understand which features influenced survival predictions.



\## Project Files



```

Titanic-Survival-Prediction

│

├── Titanic-Dataset.csv

├── Titanic\_Survival\_Prediction.ipynb

├── titanic\_model.pkl

└── README.md

```



\## Technologies Used



\* Python

\* Pandas

\* NumPy

\* Matplotlib

\* Seaborn

\* Scikit-learn



\## Conclusion



The project successfully builds a machine learning model to predict Titanic passenger survival and explains the important factors affecting predictions.



