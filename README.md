# 🍷 Wine Quality Prediction using Machine Learning

This project predicts the quality of wine based on its chemical properties such as acidity, density, alcohol content, and sulphates using multiple machine learning classifiers. The goal is to compare different models and identify the most important features affecting wine quality.

---

## 📌 Objective
To build and compare machine learning models that classify wine quality and analyze which chemical features influence the quality of wine the most.

---

## 📊 Dataset
Wine Quality Dataset (UCI Machine Learning Repository)  
Features include:
- Fixed acidity  
- Volatile acidity  
- Citric acid  
- Residual sugar  
- Chlorides  
- Free sulfur dioxide  
- Total sulfur dioxide  
- Density  
- pH  
- Sulphates  
- Alcohol  

Wine quality labels range from **3 to 8**:
- Low quality → 3–4  
- Medium quality → 5–6  
- High quality → 7–8  

⚠ The dataset is imbalanced, so accuracy alone is not sufficient for evaluation.

---

## 🧠 Models Used
- Random Forest Classifier  
- Stochastic Gradient Descent (SGD) Classifier  
- Support Vector Classifier (SVC)

---

## 🔍 Key Insights
- Random Forest performed the best among the tested models.  
- Important features affecting wine quality:
  - Alcohol  
  - Volatile acidity  
  - Sulphates  
- Feature importance analysis was used to interpret the model.  

---

## 🛠 Tech Stack
- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Jupyter Notebook  
