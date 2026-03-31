# Diabetes Prediction using Support Vector Machine (SVM)

This project implements a Machine Learning model to predict whether a patient has diabetes based on specific medical metrics. The system uses a **Support Vector Machine (SVM)** with a linear kernel to achieve high-accuracy classification.

## Project Overview
The goal of this project is to build a predictive system that can assist healthcare professionals in identifying diabetic patients using the **PIMA Diabetes Dataset**. The workflow includes data preprocessing, standardization, model training, and a custom predictive function.

## Dataset Information
The dataset consists of several medical predictor variables and one target variable (`Outcome`):
* **Pregnancies**: Number of times pregnant
* **Glucose**: Plasma glucose concentration
* **BloodPressure**: Diastolic blood pressure (mm Hg)
* **SkinThickness**: Triceps skin fold thickness (mm)
* **Insulin**: 2-hour serum insulin (mu U/ml)
* **BMI**: Body mass index (weight in kg/(height in m)^2)
* **DiabetesPedigreeFunction**: Diabetes hereditary score
* **Age**: Age in years
* **Outcome**: Class variable (0 = Non-Diabetic, 1 = Diabetic)

## Tech Stack
* **Language:** Python
* **Libraries:** * `Pandas` & `NumPy` for data manipulation
    * `Scikit-Learn` for Machine Learning algorithms and preprocessing
    * `StandardScaler` for data normalization

## Model Workflow
1.  **Exploratory Data Analysis (EDA):** Statistical analysis using `.describe()` and group-wise means to understand feature distribution.
2.  **Data Standardization:** Used `StandardScaler` to ensure all features have a mean of 0 and variance of 1, which is critical for SVM performance.
3.  **Train-Test Split:** Divided data into training (80%) and testing (20%) sets using stratified sampling to maintain class balance.
4.  **Model Training:** Initialized and trained an SVM Classifier with a `linear` kernel.
5.  **Evaluation:** * **Training Accuracy:** ~78.6%
    * **Test Accuracy:** ~77.3%


## How to Use
The project includes a **Predictive System** where you can input raw medical data to get an instant result.

```python
# Example Input
input_data = (5, 116, 74, 0, 0, 25.6, 0.201, 30)

# The system standardizes the input and predicts:
# Output: "The person is non-diabetic"
