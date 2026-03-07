# Stroke Detection using Machine Learning

## Overview
This project predicts the likelihood of a stroke using machine learning techniques. The notebook includes data preprocessing, exploratory data analysis (EDA), feature encoding, data visualization, and training multiple classification models to evaluate their performance.

## Dataset
The dataset contains healthcare information of patients with the following features:

- gender
- age
- hypertension
- heart_disease
- ever_married
- work_type
- Residence_type
- avg_glucose_level
- bmi
- smoking_status
- stroke (target variable)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading
The dataset is loaded using the Pandas library.

### 2. Data Preprocessing
- Removing unnecessary columns
- Checking missing values
- Handling categorical variables
- Encoding categorical features

### 3. Exploratory Data Analysis
Data visualization is performed using Matplotlib and Seaborn to understand relationships between features and the target variable.

### 4. Feature Preparation
Features and the target variable are separated and the dataset is split into training and testing sets.

### 5. Machine Learning Models
The following models are implemented:

- Logistic Regression
- Decision Tree Classifier
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Gradient Boosting Classifier
- AdaBoost Classifier

### 6. Model Evaluation
Models are evaluated using the following metrics:

- Accuracy Score
- F1 Score
- Mean Absolute Error
- Mean Squared Error
- Log Loss

## Project Structure
stroke-detection-project
│
├── Stroke_detection_updated_1.ipynb
├── healthcaredata.csv
└── README.md