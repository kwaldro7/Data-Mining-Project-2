# Loan Default Prediction using Classification

This project builds and evaluates machine learning models to **predict whether a loan applicant has previously defaulted**.  
We use a loan approval dataset and apply classification techniques to handle **imbalanced data** and assess model performance.

---

## 📌 Project Overview
Loan defaults are costly for financial institutions.  
This project addresses the question:  
**"Can we predict loan defaults based on applicant financial and demographic features?"**

We experiment with three classification models:
- **Logistic Regression**
- **Decision Tree**
- **Random Forest**

We also address **class imbalance** using **SMOTE (Synthetic Minority Oversampling Technique)**.

---

## 📊 Dataset
- Source: `loan_approval_dataset.csv`
- Key Features:
  - `Age`, `Income`, `Credit_Score`, `Loan_Amount`, `Loan_Term`, `Interest_Rate`
  - `Employment_Status`, `Debt_to_Income_Ratio`, `Marital_Status`
  - `Number_of_Dependents`, `Property_Ownership`, `Loan_Purpose`
- Target:
  - **`Previous_Defaults`** (0 = No Default, 1 = Default)

---

## ⚙️ Methods & Workflow
1. **Preprocessing**
   - Dropped irrelevant ID column (`Applicant_ID`)
   - Removed missing values
   - One-hot encoded categorical variables
   - Standardized features using `StandardScaler`

2. **Handling Imbalance**
   - Applied **SMOTE** to oversample minority class (defaults)

3. **Model Training**
   - Logistic Regression (baseline linear classifier)
   - Decision Tree (nonlinear, interpretable model)
   - Random Forest (ensemble, more robust against imbalance)

4. **Evaluation Metrics**
   - Accuracy
   - Confusion Matrix
   - Classification Report (Precision, Recall, F1-score)
   - ROC-AUC Score (to evaluate ranking ability on imbalanced data)

---

## ✅ Results Summary
- **Logistic Regression**: Good baseline, struggled with minority class recall  
- **Decision Tree**: More flexible but risk of overfitting  
- **Random Forest**: Best performance overall, balanced precision and recall, highest ROC-AUC  

Feature importance from Random Forest revealed **Credit Score, Income, and Debt-to-Income Ratio** as top predictors of default.

---

## 🔍 Insights
- **Credit Score** is the strongest indicator of loan default likelihood.  
- **Income and Debt-to-Income Ratio** significantly influence default risk.  
- Handling imbalance with SMOTE + Random Forest improves prediction for minority cases (defaults).  

---

## 🌍 Impact
Accurate loan default prediction models can:
- Help financial institutions reduce risk exposure  
- Improve fairness in lending decisions when carefully applied  
- Carry ethical implications — reliance on biased data can unintentionally reinforce financial inequality  

