# 🎓 AI-Based Student Performance Prediction Using Machine Learning

## 📌 Project Overview

This project uses Machine Learning algorithms to predict student academic performance and identify students who may be at academic risk.

The system analyzes student information such as study time, absences, previous failures, family education, and other academic and personal factors.

It classifies students into two categories:
- **At Risk**
- **Not at Risk**

## 🎯 Objectives

- Predict student academic performance using Machine Learning.
- Identify students who may need additional academic support.
- Compare different ML algorithms.
- Visualize student performance data.
- Save and reuse the trained ML model.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 🤖 Machine Learning Algorithms

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Support Vector Machine (SVM)

## 📂 Project Structure

```text
AI-Student-Performance-Prediction/
│
├── Untitled29.ipynb
├── student-mat.csv
├── student-por.csv
├── README.md
│
├── student_performance_model.pkl
├── student_features.pkl
└── model_comparison.csv
```

The `.pkl` and comparison files are generated when the notebook executes successfully.

## 📊 Project Features

- Dataset loading and preprocessing
- Missing value checking
- Student performance classification
- Data visualization
- Model training and comparison
- Accuracy, Precision, Recall and F1-score evaluation
- Confusion matrix
- Prediction for a new student
- Model saving and loading

## ⚙️ Installation

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

## ▶️ How to Run

1. Download or clone this repository.
2. Open Jupyter Notebook.
3. Open `Untitled29.ipynb`.
4. Run all cells.
5. View the model comparison, visualizations and prediction results.

The notebook automatically downloads the Mathematics dataset from the UCI Machine Learning Repository if it is not already available locally.

## 📚 Dataset

**Source:** UCI Machine Learning Repository

Student Performance Dataset:

https://archive.ics.uci.edu/dataset/320/student+performance

The dataset contains student demographic, social and academic information.

## 👨‍💻 Developed By

**Aryan Doke**

Electronics and Computer Science Engineering Student

SIES Graduate School of Technology

## 📌 Disclaimer

This project is developed for educational and research purposes. Predictions are experimental and should not be used as the sole basis for academic decisions about students.

---

⭐ If you find this project useful, consider starring this repository!
