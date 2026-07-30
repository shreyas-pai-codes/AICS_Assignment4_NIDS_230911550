# 🛡️ Network Intrusion Detection System (NIDS)

A Machine Learning and Deep Learning based **Network Intrusion Detection System (NIDS)** developed using the **UNSW-NB15 dataset** to classify network traffic as either **Normal** or **Malicious**. This project was created as part of the **AI in Cybersecurity (ICT4416)** course.

---

## 📖 Overview

Cyber attacks continue to evolve, making traditional signature-based detection methods less effective. This project leverages Machine Learning and Deep Learning algorithms to automatically identify malicious network traffic and improve intrusion detection accuracy.

---

## 🎯 Objectives

- Analyze the UNSW-NB15 network traffic dataset.
- Perform data preprocessing and feature engineering.
- Train multiple Machine Learning models.
- Develop a Deep Neural Network (DNN).
- Compare model performance using standard evaluation metrics.
- Identify the best-performing intrusion detection model.

---

## 📂 Dataset

This project uses the **UNSW-NB15** dataset, which contains modern network traffic with both normal and attack records.

Dataset files used:

- `UNSW_NB15_train_40k.csv`
- `UNSW_NB15_test_10k.csv`

---

## ⚙️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- Imbalanced-learn (SMOTE)

---

## 🧠 Machine Learning Models

The following models are implemented and evaluated:

- Logistic Regression
- Gaussian Naive Bayes
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- Gradient Boosting
- Deep Neural Network (DNN)

---

## 📊 Project Workflow

```
Dataset
   │
   ▼
Data Exploration (EDA)
   │
   ▼
Data Preprocessing
   │
   ├── Data Cleaning
   ├── Label Encoding
   ├── Feature Scaling
   └── SMOTE
   │
   ▼
Model Training
   │
   ▼
Model Evaluation
   │
   ▼
Performance Comparison
   │
   ▼
Best Model Selection
```

---

## 📈 Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F2 Score
- Macro F2 Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report

---

## 📁 Project Structure

```
.
├── UNSW_NB15_NIDS_Assignment.ipynb
├── UNSW_NB15_train_40k.csv
├── UNSW_NB15_test_10k.csv
├── README.md
└── requirements.txt
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/NIDS-UNSW-NB15.git
```

Navigate to the project folder:

```bash
cd NIDS-UNSW-NB15
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
UNSW_NB15_NIDS_Assignment.ipynb
```

---

## 📦 Required Libraries

```
numpy
pandas
matplotlib
seaborn
scikit-learn
imbalanced-learn
tensorflow
keras
```

Or install manually:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn tensorflow
```

---

## 📊 Results

The notebook compares the performance of different Machine Learning and Deep Learning models using various evaluation metrics. The best-performing model can be used for efficient network intrusion detection in real-world environments.

---

## 🎓 Course Information

**Course:** ICT4416 – AI in Cybersecurity

**Project:** Network Intrusion Detection System using Machine Learning

---

## 👨‍💻 Author

**Shreyas Pai**

B.Tech Information Technology  
Manipal Institute of Technology (MIT), Manipal

---

## 📄 License

This project is intended for **academic and educational purposes only**.

---

⭐ If you found this project helpful, consider giving the repository a **Star** on GitHub.
