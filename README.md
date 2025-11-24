# 🏦 Loan Default Prediction ML Project

This project builds a machine learning model to predict whether a loan applicant will **pay back their loan**.  
It includes full data preprocessing, feature engineering, model training, evaluation, and submission file generation.

---

## 📂 Project Structure
- **loan.ipynb** → Main notebook containing data loading, preprocessing, LightGBM model, evaluation, and predictions
- **submission.csv / submission1.csv** → Generated prediction files

---

## 🚀 Features
### ✔ Data Preprocessing
- Handling missing values  
- Separating numeric & categorical features  
- One-hot encoding for categorical data  
- Scaling numerical features  
- Combined using `ColumnTransformer`

### ✔ Model Training
- Model used: **LightGBM Classifier**
- Tuned with best parameters
- Fast training & high accuracy

### ✔ Model Evaluation
- Accuracy score  
- Classification report  
- Confusion matrix  

### ✔ Submission
Generates `submission.csv` with format:

## 🛠 Technologies Used
- Python  
- Pandas, NumPy  
- Scikit-learn  
- LightGBM  
- Matplotlib / Seaborn  

---

## 📊 Workflow
1. Load training & testing data  
2. Perform preprocessing  
3. Fit LightGBM model  
4. Predict loan repayment probability  
5. Export results as CSV  

---

## 📁 Output Files
- **submission.csv** → predictions from final model  
- **submission1.csv** → alternative predictions  

---

## 👨‍💻 Author
**Mohammed Hisham KT**  
ML & AI Developer