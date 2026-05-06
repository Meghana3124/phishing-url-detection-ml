# 🔐 Phishing URL Detection using Machine Learning

## 📌 Project Overview
This project is a Machine Learning-based system that detects whether a URL is **legitimate or phishing (malicious)**.  
Phishing websites are fake websites designed to steal sensitive information such as usernames, passwords, and banking details.

The goal is to automatically classify URLs to improve online safety.

---

## 🎯 Objective
To build a machine learning model that can classify URLs as:
- ✅ Safe (Legitimate)
- ❌ Phishing (Malicious)

---

## 📊 Dataset Information
- Source: Kaggle  
- Dataset contains extracted URL features such as:
  - URL length  
  - Special characters count  
  - HTTPS usage  
  - IP address presence  
  - Domain-based features  

Dataset Link: https://www.kaggle.com/datasets/elifzelik/phishing-url-features

---

## 🛠️ Technologies Used
- Python 🐍  
- Jupyter Notebook 📓  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  

---

## 🤖 Machine Learning Models Used
- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  
- Support Vector Machine (SVM)  
- K-Nearest Neighbors (KNN)  

---

## ⚙️ Workflow
1. Data Collection  
2. Data Preprocessing  
3. Exploratory Data Analysis (EDA)  
4. Feature Selection  
5. Model Training  
6. Model Evaluation  
7. Comparison of Results  

---

## 📈 Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- F1 Score  
- Confusion Matrix  

---

## 🏆 Results
Random Forest and SVM performed better compared to other models in detecting phishing URLs.

---

## 📁 Project Structure

phishing-url-detection-ml/
│
├── notebooks/
│ ├── RQ1.ipynb
│ ├── RQ2.ipynb
│ ├── RQ3.ipynb
│ ├── RQ4.ipynb
│ ├── RQ5.ipynb
│ ├── RQ6.ipynb
│ ├── RQ7.ipynb
│
├── dataset/
│
├── results/
│ ├── graphs/
│ ├── tables/
│
└── README.md


---

## 🚀 How to Run This Project
1. Clone the repository:
```bash
git clone https://github.com/your-username/phishing-url-detection-ml.git
Install required libraries:
pip install -r requirements.txt
Open Jupyter Notebook:
jupyter notebook
Run notebooks in order (RQ1 → RQ7)
📌 Key Features
Detects phishing URLs using machine learning
Compares multiple ML models
Visual analysis using graphs
Structured research-question-based workflow
Easy to extend for real-world use
🔮 Future Improvements
Deploy as a web application
Build real-time URL detection system
Improve accuracy using deep learning
Browser extension integration
