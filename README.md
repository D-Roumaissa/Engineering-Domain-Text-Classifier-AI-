# Engineering-Domain-Text-Classifier-AI-
# 🤖 Engineering Domain Text Classifier (AI)

An AI-powered Natural Language Processing (NLP) tool designed to classify technical texts into specific engineering disciplines: **Electronics** vs. **Electrotechnique**.

## 📌 Overview
This project addresses the challenge of distinguishing between closely related engineering fields. While general AI models might struggle with overlapping terminology (like "voltage" or "circuits"), this model is refined to understand the difference between **Low-Voltage Signal Processing (Electronics)** and **High-Power Electrical Systems (Electrotechnique)**.

## 🚀 Key Features
- **Technical Precision:** Specifically trained to recognize engineering keywords.
- **Confidence Scoring:** The model provides a probability percentage for each prediction.
- **Data Augmentation:** Used custom-labeled datasets to solve "Class Imbalance" issues.

## 🛠️ Tech Stack
- **Language:** Python 3.x
- **Libraries:** - `Scikit-learn` (Machine Learning)
  - `NumPy` (Numerical Processing)
  - `TfidfVectorizer` (Text Feature Extraction)

## 📊 How it Works
The model uses a **Logistic Regression** algorithm combined with **TF-IDF (Term Frequency-Inverse Document Frequency)**. 
1. **Vectorization:** Converts engineering terms into mathematical vectors.
2. **Classification:** Draws a decision boundary between "Signal-based" terms and "Power-based" terms.

## 📈 Example Results
| Input Text | Predicted Category | Confidence |
| :--- | :--- | :--- |
| "microcontroller uses a 5V signal..." | Electronics ⚡ | 56.30% |
| "three-phase induction motor..." | Electrotechnique 🏗️ | 64.25% |
