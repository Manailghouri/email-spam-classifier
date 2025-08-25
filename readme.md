# 📧 Task 1: Email Spam Classification

## 📌 Project Overview
This project is part of the **ARCH Technologies Machine Learning Tasks**.  
The goal of this task is to **classify emails (or SMS messages) as spam or not spam** using machine learning techniques.

We use the **SMS Spam Collection dataset (spam.csv)** and build a classifier using **TF-IDF** for text vectorization and **Naive Bayes** for classification.

---

## 🛠️ Features
- Preprocess text data (remove duplicates, clean labels).
- Convert email/SMS text into numerical vectors using **TF-IDF**.
- Train a **Naive Bayes classifier** for spam detection.
- Evaluate performance with **accuracy, classification report, and confusion matrix**.

---

## 📂 Project Structure
📁 Email-Spam-Classification
│── 📄 spam.csv # Dataset
│── 📄 email_spam.py # Code for spam classification
│── 📄 README.md # Documentation


---

## ⚙️ Requirements
Install the dependencies before running the project:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn

🚀 How to Run

Clone the repository:git clone https://github.com/Manailghouri/email-spam-classifier.git
cd email-spam-classifier

Run the Python script:python email_spam.py

📊 Model Performance

Model: Multinomial Naive Bayes
Feature Extraction: TF-IDF (max_features=3000)
Train-Test Split: 80/20

Metrics (Example Results)
Accuracy: 0.9821

Classification Report:
              precision    recall  f1-score   support

           0       0.99      0.98      0.99       965
           1       0.96      0.98      0.97       150

    accuracy                           0.98      1115
   macro avg       0.98      0.98      0.98      1115
weighted avg       0.98      0.98      0.98      1115


