# 🦠 Disease-prediction-ml-typhoid


This project applies Machine Learning techniques to predict Typhoid Fever status in adolescents using clinical and symptom-based data.

## 📊 Project Overview

Typhoid fever remains a major public health concern in developing countries. Early detection is often difficult due to limited diagnostic resources. This project builds a predictive model to assist in early classification of typhoid cases using machine learning.

## 🎯 Objectives

- Build a predictive model for typhoid diagnosis
- Compare multiple ML algorithms:
  - Logistic Regression
  - Random Forest
  - Support Vector Machine (SVM)
- Evaluate model performance using standard metrics

## 🧠 Machine Learning Workflow

1. Data Collection
2. Data Cleaning & Preprocessing
3. Feature Selection
4. Model Training
5. Model Evaluation
6. Model Comparison

## 🧪 Models Used

- Logistic Regression
- Random Forest Classifier
- Support Vector Machine (SVM)

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

<!-- ## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook
  --> 
  
## 🛠️ Tech Stack

- R Programming Language
- Tidyverse Ecosystem (dplyr, tidyr, ggplot2)
- Caret Machine Learning Framework
- Classical Machine Learning Models:
  - Logistic Regression (glm)
  - Random Forest (randomForest)
  - Support Vector Machine (e1071)
- Data Visualization: ggplot2
- Development Environment: RStudio / R Notebook

## 📂 Dataset

The dataset contains patient symptoms and clinical features used to predict Typhoid status (Positive/Negative).

## 📁 Project Structure

```text
clinical-ml-typhoid-prediction/
│
├── data/
│   └── Typhoid_dataset.csv
│
├── R/
│   ├── data_preprocessing.R
│   ├── exploratory_analysis.R
│   ├── model_evaluation.R
│   └── model_training.R
│
└── README.md
```

## Current status

The end-to-end model is not runnable yet. `data/Typhoid_dataset.csv` is empty, and only `R/data_preprocessing.R` contains work; the other three R scripts are placeholders. The preprocessing script has been made syntactically valid by removing a stray `OR` line and the `<---- Still in progress ---->` marker.

## Running what exists

From the repository root in RStudio, install `tidyverse`, `caret`, `randomForest` and `e1071`, then run:

```r
source("R/data_preprocessing.R")
```

All paths in the script are relative to the project root. The script reads `data/Typhoid_dataset.csv`, maps `Typhoid.Status` to `Negative`/`positive`, and writes `data/typhoid_cleaned.csv` once the raw file is populated.

## 🏆 Results (pending)

Logistic regression, random forest and SVM are planned models. No trained model, metric table or confusion matrix is committed yet.



<!--
## 🚀 How to Run This Project

```bash
git clone https://github.com/your-username/typhoid-prediction-ml.git
cd typhoid-prediction-ml
pip install -r requirements.txt
-->
