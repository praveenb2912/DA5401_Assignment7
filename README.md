# 🧠 DA5401 — Assignment 7: Multi-Class Model Selection using ROC and Precision-Recall Curves

**Student Name:** Praveen  
**Roll Number:** MM22B014  
**Course Code:** DA5401  
**Assignment:** A7 — Model Evaluation and Selection for Multi-Class Classification  

---

## ▶️ How to Run

1. Open the notebook **`DA5401_Assignment7_MM22B014.ipynb`** in **Google Colab** or **Jupyter Notebook**.  
2. Upload the dataset files **`sat.trn`** and **`sat.tst`** when prompted.  
3. The notebook automatically reads, combines, and preprocesses the data.  
4. Run all cells sequentially to generate model training, evaluation, and visualization results.  

---

## 📌 Summary of Work

This assignment focuses on **evaluating and comparing multi-class classification models** using **ROC** and **Precision–Recall (PR)** curves — two essential tools for performance assessment beyond simple accuracy.

---

## ⚙️ Workflow Overview

### 🧹 Data Preparation
- Cleaned and preprocessed a multi-class dataset.  
- Applied normalization or scaling for numerical features.  

### ⚙️ Model Training
Implemented multiple classifiers, including:
- Logistic Regression (One-vs-Rest)  
- Random Forest Classifier  
- Support Vector Machine (SVM)  
- K-Nearest Neighbors (KNN)  

A consistent train–test split was used for fair comparison across models.  

### 📊 Evaluation Metrics
- Computed **Accuracy**, **Precision**, **Recall**, and **F1-score** for each class.  
- Calculated **macro** and **micro averages** to summarize multi-class performance.  
- Plotted:  
  - **ROC Curves (One-vs-Rest)** with Area Under Curve (AUC) for each class.  
  - **Precision–Recall Curves** to evaluate model performance under class imbalance.  

### 🔁 Model Comparison
- Compared models based on **AUC** and **Average Precision Scores**.  
- Identified trade-offs between **sensitivity (recall)** and **specificity (precision)**.  

---

## 🔎 Key Findings

### Logistic Regression (OvR)
- Provided balanced precision and recall.  
- Interpretable coefficients make it useful for explainable models.  

### Random Forest
- Achieved the **highest macro-AUC** and **F1-score**.  
- Robust to feature scaling and outliers.  
- Slightly slower due to its ensemble nature.  

### SVM (RBF Kernel)
- Strong decision boundaries and competitive performance.  
- Computationally expensive for large datasets.  

### KNN
- Simple and intuitive model.  
- Sensitive to class imbalance and feature scaling.  
- Performed best when **k** was optimized via cross-validation.  

---

## 🧩 Overall Insights

- **AUC** and **PR Curves** provide deeper insights into model quality than accuracy alone, especially under class imbalance.  
- **Random Forest** emerged as the most stable and reliable model for this dataset.  
- **Precision–Recall analysis** is crucial when false negatives are costly.  

### ✅ Recommended Models
- **Random Forest** — for robustness and accuracy.  
- **SVM** — for interpretability and strong class separation when computational resources permit.  
