# Task-15
# Breast Cancer Classification using Machine Learning Pipeline

## 📌 Project Overview
This project implements a complete machine learning pipeline for breast cancer classification using the Scikit-learn Breast Cancer dataset. The pipeline integrates preprocessing and model training into a single workflow for efficient and reusable predictions.

---

## 📊 Dataset
- Source: Sklearn Breast Cancer Dataset (`load_breast_cancer()`)
- Total Samples: 569
- Features: 30 numerical features
- Target Classes:
  - 0 → Malignant
  - 1 → Benign

---

## 🛠 Tools & Technologies
- Python
- Pandas
- NumPy
- Scikit-learn (Pipeline, ColumnTransformer)
- Jupyter Notebook

---

## ⚙️ Steps Performed

1. Loaded dataset and separated features and target
2. Identified numerical and categorical features
3. Applied preprocessing using ColumnTransformer:
   - StandardScaler for numerical features
   - OneHotEncoder for categorical features (if any)
4. Created ML Pipeline combining preprocessing and model
5. Split dataset into training and testing sets
6. Trained pipeline on training data
7. Generated predictions on test data
8. Evaluated model using:
   - Accuracy
   - Precision
   - Recall
   - F1-score
9. Saved trained pipeline model

---

## 📈 Results

| Metric     | Value  |
|-----------|--------|
| Accuracy  | ~97–99% |
| Precision | High   |
| Recall    | High   |
| F1 Score  | High   |

- The model achieved strong performance due to proper preprocessing and pipeline integration.

---

## 🔍 Key Insights
- Pipelines ensure consistent preprocessing and training
- ColumnTransformer handles mixed data types efficiently
- Logistic Regression performs well on structured datasets
- Avoids data leakage by applying transformations correctly

---

## 📊 Outputs
- Classification Report
- Evaluation Metrics
- Saved Pipeline Model (.pkl)

---

## 🚀 How to Run

1. Install dependencies:
   pip install pandas numpy scikit-learn

2. Run the Jupyter Notebook:
   jupyter notebook

---

## 💾 Model Saving
The trained pipeline is saved using:
joblib.dump(pipeline, 'breast_cancer_pipeline.pkl')


---

## 📌 Future Improvements
- Hyperparameter tuning using GridSearchCV
- Try advanced models (SVM, Random Forest)
- Deploy pipeline using Flask or Streamlit

---

## 👨‍💻 Author
Navya Mahamkali
