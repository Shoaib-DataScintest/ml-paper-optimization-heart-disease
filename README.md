# Heart Disease Prediction Using Machine Learning: A Paper Re-engineering and Optimization Study

This repository contains the replication, optimization, and re-engineering of the machine learning models presented in the 2021 study by Bharti et al. titled *"Prediction of Heart Disease Using a Combination of Machine Learning and Deep Learning"*. 

As an extension of the original research, this project introduces data preparation pipeline enhancements and implements **XGBoost** as a novel architectural contribution to optimize prediction accuracy and clinical safety (Recall).

## 📌 Project Overview
* **Objective:** Benchmark baseline paper models, optimize performance metrics on tabular medical data, and minimize dangerous False Negatives.
* **Problem Type:** Binary Classification (0 = No Disease, 1 = Disease)
* **Dataset:** UCI Cleveland Heart Disease Repository (303 patient records, 14 clinical features)
* **Course Reference:** CS-5033
* **Institution:** University of Management and Technology (UMT), Lahore

---

## 🛠️ Data Preparation Pipeline
To guarantee a robust evaluation environment, a rigorous 6-step preprocessing pipeline was engineered:
1. **Header Reconstruction:** Manually assigned 14 specific feature attributes to the raw UCI dataset.
2. **Imputation:** Identified 6 missing entries (`'?'`) and imputed them using feature column medians to maintain total row integrity.
3. **Target Binarization:** Compressed the original multi-class risk assessment score (0 to 4) into a clean binary mapping ($>0 \rightarrow 1$).
4. **Feature Scaling:** Applied `StandardScaler` to prevent feature dominance and assure unit variance across clinical measurements.
5. **Stratified Split:** Executed an 80/20 train/test split preserving precise class proportions.
6. **Cross-Validation:** Bound all evaluation frameworks to a 5-Fold Stratified Cross-Validation schema for maximum reliability.

---

##  Model Performance Baseline vs. Optimization

By refining the pipeline and utilizing optimized hyperparameters, our implementations consistently outperformed the results reported in the reference paper across traditional classifiers.

### Comparative Evaluation Matrix

| Model Class | Paper Accuracy | Our Accuracy | Performance Delta | Optimized Recall |
| :--- | :---: | :---: | :---: | :---: |
| **Random Forest** | 80.3% | **90.2%** | **+9.9%** | — |
| **SVM (RBF Kernel)** | 83.2% | **86.9%** | **+3.7%** | — |
| **Logistic Regression** | 83.3% | **85.2%** | **+1.9%** | — |
| **K-Nearest Neighbors** | 84.8% | **85.2%** | **+0.4%** | — |
| **Decision Tree** | 82.3% | 78.7% | −3.6% | — |
| **XGBoost (Our Contribution)** | *Not Evaluated* | **88.5%** | **+3.7% vs Paper Best** | **92.9%** |

---
---
<img width="1983" height="945" alt="image" src="https://github.com/user-attachments/assets/aea7d9fa-edc5-4f24-9615-a909b5780262" />

---
## 🚀 Novel Contribution: XGBoost Integration
While traditional models achieved high raw accuracy, medical applications dictate a critical need to eliminate **False Negatives** (missed diagnoses). XGBoost was introduced to specifically minimize clinical risk by utilizing sequential gradient boosting ($200$ shallow estimators, $\text{learning\_rate} = 0.05$, $\text{max\_depth} = 3$).

### Why This Matters Clinically
* **Optimized Recall:** Achieved **92.9% Recall** on the test boundary, minimizing missed positive cases to just 2 out of 28 high-risk patients.
* **Regularization Overlap:** Built-in L1 ($\alpha=0.1$) and L2 ($\lambda=1.0$) constraints successfully averted model overfitting on the small tabular feature space.

---

## 👥 Authorship & Acknowledgments
* **Researcher:** M. Shoaib Inksar (F2025393023)
* **Academic Advisor:** Dr. Ashfaq Ahmad
* **Affiliation:** University of Management and Technology (UMT)
* **Primary Reference:** Bharti R. et al. (2021). *Prediction of Heart Disease Using a Combination of Machine Learning and Deep Learning.* DOI: 10.1155/2021/8387680
