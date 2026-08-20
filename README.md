# 🩺 Diabetes Prediction

## 📌 Overview
This project aims to predict the likelihood of diabetes in patients using machine learning techniques. By analyzing health-related features such as glucose levels, BMI, age, and other medical indicators, the model provides a classification output (diabetic vs. non-diabetic).  

The project leverages **Python**, **Jupyter Notebooks**, and **scikit-learn** to build, train, and evaluate predictive models.

## ⚙️ Features
- Data preprocessing (handling missing values, scaling, normalization).
- Train-test split with **stratification** to preserve class balance.
- Implementation of **Support Vector Machine (SVM)** with different kernels (linear, polynomial, RBF).
- Evaluation metrics: accuracy, precision, recall, F1-score, confusion matrix.
- Visualizations for better understanding of data distribution and model performance.

---

## 🚀 Getting Started
### Prerequisites
- Python 3.8+
- Jupyter Notebook
- Libraries: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`

### Installation
```bash
git clone https://github.com/parikhhinal31-ba/Diabetes-Prediction.git
cd Diabetes-Prediction
pip install -r requirements.txt
```

### Running the Notebook
```bash
jupyter notebook notebooks/Diabetes\ Prediction.ipynb
```

---

## 🧠 Key Concepts
- **Axis=1** → Apply operations row-wise (across columns).
- **Stratify** → Ensures balanced class distribution in train/test splits.
- **Random State** → Fixes randomness for reproducibility.
- **SVM** → Finds the optimal hyperplane for classification.
- **Support Vectors (SVP)** → Critical points defining the decision boundary.
- **Kernel** → Functions (linear, polynomial, RBF) that allow SVM to handle non-linear data.

---

## 📊 Example Workflow
1. Load dataset.
2. Preprocess features (scaling, handling missing values).
3. Split dataset using `train_test_split(X, y, stratify=y, random_state=42)`.
4. Train SVM classifier with chosen kernel.
5. Evaluate performance using metrics and visualizations.

---

## 🏆 Results
- Achieved high accuracy with **RBF kernel SVM**.
- Stratification ensured balanced evaluation across diabetic and non-diabetic classes.
- Visualizations highlighted feature importance and class separability.
