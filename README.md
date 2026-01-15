# CSC14003 - INTRODUCTION TO ARTIFICIAL INTELLIGENCE
## PROJECT 3: DECISION TREE CLASSIFICATION

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter)
![Sklearn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

Welcome to our submission for **PROJECT 3**. This project explores the power of **Decision Tree** models to classify data across three diverse datasets: **Diabetes** (Medical), **Abalone** (Biological), and **Telco Customer Churn** (Business). We strictly analyze the impact of **pruning (tree depth)** and **data splitting strategies**.

---

## 👥 GROUP MEMBERS

| No. | Student ID | Full Name | Role |
|:---:|:---:|:---|:---|
| **1** | **23120368** | **Nguyễn Đức Tiến** | **Leader** (Diabetes, Report Synthesis) |
| **2** | 23120357 | Nguyễn Trịnh Quang | Member (Abalone Analysis) |
| **3** | 23120378 | Nguyễn An Trí | Member (Telco Churn Analysis) |
| **4** | 20120242 | Nguyễn Phúc Ân | Member (Comparative Analysis, Format) |

---

## 📂 SUBMISSION STRUCTURE

Please refer to the following structure for grading:

```plaintext
[Student_ID]_Lab3/
├── data/                               # Raw Datasets
│   ├── diabetes.csv                    # Dataset 1
│   ├── abalone_original.csv            # Dataset 2
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv # Dataset 3
│
├── figures/                            # Generated graphs (for Diabetes)
│
├── notebooks/                          # Analysis Code (Jupyter Notebooks)
│   ├── 1_Diabetes.ipynb                # Task 1: Binary Classification
│   ├── 2_abalone_origin.ipynb          # Task 2: Multi-class Classification
│   └── 3_Telco_Churn.ipynb             # Task 3: Churn Prediction (Imbalanced)
│
├── REPORT.pdf                          # FINAL REPORT (Detailed Insights)
├── requirements.txt                    # Dependencies
└── README.md                           # You are reading this!
```

---

## SETUP & EXECUTION GUIDE

### 1. Environment Setup
Open your terminal in this folder and verify you have Python installed. Then run:

```bash
pip install -r requirements.txt
```
> **Information:** Ensure **Graphviz** is installed on your OS to visualize decision trees.
> *   **Ubuntu:** `sudo apt-get install graphviz`
> *   **Windows:** [Download Installer here](https://graphviz.org/download/)

### 2. Running the Analysis
Launch the notebook server:
```bash
jupyter notebook
```
Navigate to the `notebooks/` folder and execute the files in order:
1.  **`1_Diabetes.ipynb`**: Analyzes physiological indicators. Generates figures in `figures/`.
2.  **`2_abalone_origin.ipynb`**: Analyzes physical measurements to predict age. *Focus on depth pruning.*
3.  **`3_Telco_Churn.ipynb`**: Analyzes customer retention. *Focus on class imbalance.*

### 3. View Results
*   **Visualizations**: All charts and trees are displayed directly inside the `.ipynb` files.
*   **Statistical Insights**: Please open **`REPORT.pdf`** for the formal evaluation and comparative analysis.

---

## KEY FINDINGS SUMMARY

| Dataset | Type | Best Config | Accuracy | Conclusion |
|:---|:---:|:---|:---:|:---|
| **Diabetes** | Binary | 80/20, Full Tree | **99.04%** | Strong signals led to perfect generalization without pruning. |
| **Abalone** | Multi-class | 90/10, Depth=5 | **~28.6%** | High noise required pruning (Depth 5) to prevent overfitting. |
| **Telco** | Binary | 80/20, Depth=6 | **~78.8%** | Pruning to Depth 6 significantly improved churn prediction (+6%). |

---

## ✅ CHECKLIST FOR GRADING

- [Completed] **Analysis of Diabetes Dataset (30%)**
- [Completed] **Analysis of Abalone Dataset (30%)**
- [Completed] **Analysis of Additional Dataset (30%)**
- [Completed] **Comparative Analysis (5%)** (See Report)
- [Completed] **Well-structured Notebooks (5%)**

---
<div align="center">
  <b>VNUHCM - UNIVERSITY OF SCIENCE</b><br>
  Faculity of Information Technology
</div>
