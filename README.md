# Spam Mail Detector 📧

## Objective
The goal of this project is to build a **machine learning classifier** that can automatically distinguish between **spam** and **non-spam (ham)** messages using textual data.

This project demonstrates the complete workflow of a **basic NLP classification system**.

---

## 📊 Dataset
- **SMS Spam Collection Dataset (UCI Machine Learning Repository)**
- Contains **5,574 SMS messages**
- Labels:
  - `ham` → Non-spam
  - `spam` → Spam

Each message is stored as plain text and labeled accordingly.

---

## ⚙️ Steps Performed
1. Loaded the dataset and labels (spam / ham)
2. Text preprocessing:
   - Converted text to lowercase
   - Removed stopwords
3. Feature extraction using **TF-IDF Vectorization**
4. Split data into training and testing sets
5. Trained machine learning models
6. Evaluated models using standard metrics

---

## 🤖 Models Used
- **Multinomial Naive Bayes**
- **Logistic Regression**

Both models are commonly used and effective for text classification tasks.

---

## 📈 Evaluation Metrics
- Accuracy
- Precision
- F1 Score
- Classification Report
- Confusion Matrix

---

## ✅ Results
- Achieved **high accuracy (≈ 97–99%)** on the test dataset
- Logistic Regression and Naive Bayes both performed well
- Results confirm that the model can effectively detect spam messages

> Note: High accuracy is expected due to the quality and size of the dataset.

---

## 🛠️ Tech Stack
- Python
- Jupyter Notebook
- Pandas
- NumPy
- scikit-learn
- Matplotlib
- Seaborn

---


