# 📩 Message Intelligence System using Machine Learning

## 📌 Project Overview

The **Message Intelligence System** is a machine learning project that classifies messages as **Spam** or **Not Spam (Ham)**. The project uses various classification algorithms to identify unwanted messages and compares their performance using standard evaluation metrics.

---

## 🎯 Objectives

- Build an intelligent spam message detection system.
- Preprocess and clean the dataset.
- Train multiple machine learning classifiers.
- Compare model performance.
- Select the best-performing model for message classification.

---

## 📂 Dataset

**Dataset Name:**

`Message_Intelligence_Dataset_5200.xlsx`

The dataset contains message-related features such as:

- Message ID
- Message Text
- Message Length
- Word Count
- Number of URLs
- Number of Digits
- Number of Special Characters
- Spam Keyword Score
- Legitimate Keyword Score
- Sender Activity Score
- Sender Account Age
- Messages Sent in Last 24 Hours
- Timestamp
- Hour of Day
- Day of Week
- Spam Label (Target)

---

## 🛠 Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## 🤖 Machine Learning Models

- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Gaussian Naive Bayes

---

## 📊 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report
- ROC Curve
- AUC Score

---

## ⚙️ Data Preprocessing

The following preprocessing steps were performed:

- Loaded the dataset
- Checked missing values
- Removed duplicate records
- Converted timestamp into useful features
- Encoded categorical variables
- Filled missing values
- Feature Scaling using StandardScaler
- Train-Test Split (80:20)

---

## 📈 Visualizations

- Class Distribution
- Correlation Heatmap
- Confusion Matrix
- ROC Curve
- Accuracy Comparison
- Precision Comparison
- Recall Comparison
- F1-Score Comparison

---

## 📁 Project Structure

```
Message_Intelligence_System/
│
├── Message_Intelligence_System.ipynb
├── Message_Intelligence_Dataset_5200.xlsx
├── README.md
├── Model_Comparison.csv
├── KNN_Model.pkl
├── SVM_Model.pkl
├── Naive_Bayes_Model.pkl
├── Images/
│   ├── Confusion_Matrix.png
│   ├── ROC_Curve.png
│   ├── Accuracy_Comparison.png
│   ├── Precision_Comparison.png
│   ├── Recall_Comparison.png
│   └── F1_Comparison.png
└── Report.pdf
```

---

## 🚀 How to Run

1. Open the notebook in **Google Colab**.
2. Upload the dataset (`Message_Intelligence_Dataset_5200.xlsx`).
3. Install the required libraries if necessary.
4. Run all notebook cells sequentially.
5. Review the generated evaluation metrics, graphs, and model comparison.

---

## 📋 Results

The project compares the performance of **KNN**, **Support Vector Machine (SVM)**, and **Naive Bayes** classifiers using Accuracy, Precision, Recall, F1-Score, and AUC Score. The best-performing model is selected based on these evaluation metrics.

---

## 🔮 Future Scope

- Implement advanced models such as XGBoost and LightGBM.
- Apply Natural Language Processing (NLP) techniques such as TF-IDF and Word Embeddings.
- Develop a real-time spam detection system.
- Deploy the model using Flask or Streamlit.
- Integrate the system with email or messaging applications.

---

## 👩‍💻 Author

**Sujit Sarvaiya**

Master of Computer Applications (MCA)

### Skills
- Python
- Machine Learning
- Data Analysis
- HTML
- CSS
- JavaScript
- PHP
- WordPress

---

## 📜 License

This project is developed for **academic and educational purposes only**.
