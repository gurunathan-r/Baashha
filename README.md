# 🛡️ Baashha – Advanced Phishing URL Detection Framework Using Data Analysis

Baashha is an advanced phishing URL detection framework designed to safeguard users and organizations from deceptive web links used in phishing attacks. It focuses on identifying **visually misleading URLs** that exploit sophisticated obfuscation techniques commonly used by attackers.

---

## 🚀 Overview

Modern phishing attacks no longer rely on simple fake domains. Instead, attackers use advanced tricks such as look-alike characters, invisible Unicode symbols, and subtle typos to deceive users. **Baashha** addresses this challenge by combining **URL structure analysis**, **webpage content inspection**, and **machine learning models** to deliver a scalable and adaptive defense mechanism.

Unlike traditional rule-based systems, Baashha continuously improves its detection capability, allowing it to adapt to evolving phishing strategies without requiring complete retraining.

---

## ✨ Key Features

- 🔍 **Advanced URL Deception Detection**
  - Homograph attacks
  - Zero-width & invisible Unicode characters
  - Punycode abuse
  - Bit-squatting & typo-squatting

- 🌐 **Hybrid Detection Approach**
  - URL structure analysis
  - Webpage content analysis for higher accuracy

- 🧠 **Adaptive Machine Learning Pipeline**
  - Automatically updates detection logic
  - Resistant to new and unseen attack patterns

- 🎯 **Customizable Security Profiles**
  - Adjustable for individuals, enterprises, and organizations
  - Flexible risk and sensitivity configurations

- 📊 **Multiple ML Models Implemented**
  - Logistic Regression  
  - Ridge & Lasso Regression  
  - Decision Tree  
  - K-Nearest Neighbors (KNN)  
  - Support Vector Classifier (SVC)  
  - Random Forest (including Top-20 feature comparison)

---

## 🏗️ Project Structure



├── data_preprocessing.py
├── data_visualization.py
├── handle_outliers.py
├── train_logistic_regression.py
├── Train_Ridge_Lasso.py
├── train_decision_tree.py
├── train_knn.py
├── train_random_forest.py
├── train_svc.py
├── Model_Evaluation.py
├── random_forest_top20_vs_all.py
├── model_testing.py
├── app.py


---

## ▶️ Running the Project

To execute the **entire pipeline in a single run**, simply run:

```bash
python main.py

