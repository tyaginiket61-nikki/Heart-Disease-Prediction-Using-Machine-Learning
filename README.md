# Heart Disease Prediction Using Machine Learning

## Overview

Heart Disease Prediction is a Machine Learning project that predicts the likelihood of a patient having heart disease based on various medical attributes. Early detection of heart disease can help healthcare professionals make timely decisions and improve patient outcomes.

This project uses supervised machine learning techniques to analyze patient health data and classify whether a patient is at risk of heart disease.

---

## Project Highlights

- Performed data cleaning and preprocessing
- Conducted Exploratory Data Analysis (EDA)
- Applied feature engineering and data transformation
- Trained and evaluated classification models
- Predicted heart disease risk based on patient data
- Generated insights from medical features

---

## Problem Statement

Heart disease is one of the leading causes of death worldwide. Accurate and early prediction can assist healthcare providers in identifying high-risk patients and taking preventive measures.

The objective of this project is to build a machine learning model that predicts the presence of heart disease using clinical and demographic data.

---

## Dataset

The dataset contains patient health information such as:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol Level
- Fasting Blood Sugar
- Resting ECG Results
- Maximum Heart Rate Achieved
- Exercise-Induced Angina
- ST Depression
- Number of Major Vessels
- Thalassemia
- Target (Heart Disease Presence)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Collection
- Loaded and explored the heart disease dataset.

### 2. Data Preprocessing
- Checked missing values
- Removed inconsistencies
- Prepared data for training

### 3. Exploratory Data Analysis (EDA)
- Analyzed feature distributions
- Identified correlations
- Visualized important medical indicators

### 4. Feature Engineering
- Selected relevant features
- Prepared input data for machine learning models

### 5. Model Training
- Split data into training and testing sets
- Trained classification models
- Compared model performance

### 6. Model Evaluation
Evaluated the model using:

- Accuracy Score
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix

### 7. Prediction
Predicted whether a patient is at risk of heart disease based on medical attributes.

---

## Results

The machine learning model successfully identified patterns associated with heart disease risk and achieved strong predictive performance on unseen data.

Important contributing factors include:

- Chest Pain Type
- Maximum Heart Rate
- Cholesterol Level
- Blood Pressure
- Exercise-Induced Angina
- Age

---

## Project Structure

```text
Heart-Disease-Prediction/
│
├── data/
│   └── heart.csv
│
├── notebooks/
│   └── Heart_Disease_Prediction.ipynb
│
├── models/
│   └── trained_model.pkl
│
├── images/
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   └── confusion_matrix.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/heart-disease-prediction.git
```

### Navigate to Project Directory

```bash
cd heart-disease-prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

```bash
jupyter notebook
```

Open `Heart_Disease_Prediction.ipynb` and run all cells.

---

## Sample Visualizations

### Correlation Heatmap

```markdown
![Correlation Heatmap](images/correlation_heatmap.png)
```

### Feature Importance

```markdown
![Feature Importance](images/feature_importance.png)
```

### Confusion Matrix

```markdown
![Confusion Matrix](images/confusion_matrix.png)
```

---

## Model Performance

The model was evaluated using multiple classification metrics to ensure reliable prediction performance:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

---

## Business & Healthcare Impact

- Supports early heart disease risk assessment
- Assists healthcare professionals in decision-making
- Enables preventive healthcare measures
- Reduces diagnostic delays
- Encourages data-driven medical analysis

---

## Future Improvements

- Deploy the model using FastAPI and Streamlit
- Integrate real-time patient data
- Experiment with advanced models such as XGBoost and Random Forest
- Develop a healthcare dashboard for risk prediction

---

## Key Skills Demonstrated

- Machine Learning
- Classification Modeling
- Data Preprocessing
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Model Evaluation
- Healthcare Analytics
- Data Visualization

---

## Author

**Niket Tyagi**

Aspiring Machine Learning Engineer passionate about Machine Learning, Data Science, NLP, and Generative AI.

---

⭐ If you found this project useful, consider giving it a star.
