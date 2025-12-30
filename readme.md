#  Decision Tree Classifier – Titanic Dataset (Kaggle)

This project demonstrates a **Decision Tree Classifier** implemented using **Python** and **scikit-learn** on the popular **Titanic: Machine Learning from Disaster** dataset from Kaggle.  
The goal is to predict whether a passenger **survived** the Titanic disaster based on selected features.

---

##  Project Overview

- **Algorithm:** Decision Tree  
- **Type:** Supervised Machine Learning (Classification)  
- **Dataset:** Titanic (Kaggle)  
- **Language:** Python  
- **Libraries:** pandas, numpy, scikit-learn  

---

## Dataset Information

- **File Used:** `train.csv`

### Features
- `Pclass` – Passenger class  
- `Sex` – Gender  
- `Age` – Age of passenger  
- `Fare` – Ticket fare  
- `Embarked` – Port of embarkation  

### Target
- `Survived`  
  - `0` → Did not survive  
  - `1` → Survived  

---

## Workflow

1. Load the Titanic dataset  
2. Select relevant columns  
3. Handle missing values in `Age` and `Embarked`  
4. Encode categorical variables  
5. Split data into training and testing sets  
6. Train a Decision Tree classifier  
7. Evaluate the model using accuracy, confusion matrix, and classification report  

---

## Model Details

- **Splitting Criterion:** Gini Impurity  
- **Maximum Depth:** 5  
- Decision Trees do not require feature scaling  
- Depth control is used to reduce overfitting  

---