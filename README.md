# ⚽ Football Match Outcome Prediction using Machine Learning

## 📌 Overview

This project predicts **football match outcomes (Win, Draw, or Loss)** using various Machine Learning classification algorithms. It uses historical FIFA World Cup match statistics to train and evaluate multiple classification models.

The notebook demonstrates a complete end-to-end machine learning workflow, including:

* Data loading and preprocessing
* Exploratory Data Analysis (EDA)
* Data cleaning and handling missing values
* Feature engineering and encoding
* Model training
* Model evaluation
* Performance comparison

---

## 📂 Dataset

The project uses the following dataset:

**`fifa_wc_mens_match_dataset_1970_2022.csv`**

The dataset contains statistics from FIFA Men's World Cup matches between **1970 and 2022**, including features such as:

* Goals scored
* Ball possession
* Shots
* Passes
* Fouls
* Yellow/Red cards
* Team information
* Match statistics
* Match outcome

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 🤖 Machine Learning Models

The following classification algorithms are implemented and compared:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* K-Nearest Neighbors (KNN)
* Support Vector Machine (SVM)

---

## 📊 Workflow

1. Import libraries
2. Load dataset
3. Perform Exploratory Data Analysis (EDA)
4. Handle missing values
5. Encode categorical variables
6. Feature selection
7. Split dataset into training and testing sets
8. Train multiple classification models
9. Evaluate model performance
10. Compare model accuracy and other metrics

---

## 📈 Evaluation Metrics

The models are evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

---

## 📁 Project Structure

```text
.
├── Classifier_Project.ipynb
├── fifa_wc_mens_match_dataset_1970_2022.csv
└── README.md
```

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/football-match-classification.git
cd football-match-classification
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Classifier_Project.ipynb
```

and run all cells.

---

## 🎯 Project Objective

The primary objective of this project is to determine which machine learning classifier performs best for predicting football match outcomes using historical match statistics. It also provides insights into the factors that influence match results.

---

## 📌 Future Improvements

* Hyperparameter tuning using GridSearchCV
* Cross-validation
* Feature importance analysis
* Ensemble learning methods
* Model deployment using Flask or Streamlit
* Interactive dashboard for match prediction

---

## 📄 License

This project is intended for educational and learning purposes.

---

## 👨‍💻 Author

**Chahat Ahuja**
