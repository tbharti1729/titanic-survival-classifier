# Titanic Survival Classifier

A machine learning project that predicts passenger survival on the Titanic using Logistic Regression.  
The project demonstrates the complete ML workflow: baseline modeling, data cleaning, feature encoding, scaling, model training, and evaluation.

---

## 📌 Problem Statement
Given passenger information such as age, gender, class, and fare, predict whether a passenger survived the Titanic disaster.

Target variable:
- `Survived` (1 = Survived, 0 = Did Not Survive)

---

## 📂 Dataset
- Source: Kaggle Titanic Dataset
- File used: `train.csv`

---

## ⚙️ Tech Stack
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

## 🔄 Project Workflow

1. **Data Loading**
   - Read dataset using Pandas
   - Inspect missing values and data types

2. **Baseline Model**
   - Minimal preprocessing
   - Simple Logistic Regression
   - Establish performance benchmark

3. **Data Cleaning**
   - Age imputation using median grouped by Sex and Pclass
   - Missing values handled for Embarked and Fare
   - Categorical encoding using one-hot encoding

4. **Feature Scaling**
   - StandardScaler applied to numeric features
   - Required for Logistic Regression optimization

5. **Model Training**
   - Logistic Regression trained on cleaned and scaled data

6. **Evaluation**
   - Accuracy used to compare baseline vs cleaned model
   - Validation split to avoid data leakage

---

## 📊 Results

| Model | Accuracy |
|------|----------|
| Baseline Logistic Regression | ~81% |
| Cleaned & Scaled Model | ~82% |

Cleaning and proper preprocessing resulted in improved model performance, indicating that missing value handling and feature preparation significantly impact predictive accuracy.

---

## 📈 Conclusion
The project shows that while a baseline model provides a strong reference point, thoughtful preprocessing improves reliability and performance. Logistic Regression effectively captures key survival patterns such as passenger class, gender, and fare.

---

## 🚀 Future Improvements
- Feature engineering (family size, title extraction)
- Try non-linear models (Random Forest, XGBoost)
- Use precision, recall, and confusion matrix for deeper evaluation

---

