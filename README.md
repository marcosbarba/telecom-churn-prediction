# 📉 Telecom Customer Churn Prediction: A Machine Learning Approach

This repository contains an end-to-end binary classification project designed to predict customer churn for a telecommunications company. The project bridges the gap between technical machine learning implementation and business value, focusing on optimizing models to minimize the financial impact of customer attrition.

## 🗂️ Project Structure

The repository is organized to ensure reproducibility and clean code practices:

- `notebooks/churn_modeling_and_evaluation.ipynb`: The core Jupyter Notebook containing the full pipeline, from Exploratory Data Analysis (EDA) to model training and evaluation.
- `docs/technical_report.pdf`: A comprehensive technical report detailing the mathematical justifications, methodology, and business conclusions (source code available in `docs/technical_report.tex`).
- `docs/graphics/`: Contains all the generated plots, ROC curves, confusion matrices, and visualizations referenced in the technical report.
- `docs/problem_statement.pdf`: The original business problem description and requirements.
- `data/`: Directory reserved for the dataset (`BBDD_ML_TAREA.csv`).

## 🛠️ Methodology

### 1. Exploratory Data Analysis (EDA) & Robust Preprocessing
A thorough analysis was conducted to understand feature distributions and handle inconsistencies:
- Addressed null values and removed duplicates.
- Built modular **Pipelines** for dynamic preprocessing, applying tailored imputation, scaling, and One-Hot Encoding depending on the feature's nature.
- Integrated all transformations using `ColumnTransformer` and applied strict `fit_transform` rules on the training set to **prevent data leakage**.

### 2. Feature Selection Strategies
To identify the most predictive variables, two distinct approaches were implemented and compared:
- **Logistic Regression with RFE (Recursive Feature Elimination):** A linear approach to extract core drivers.
- **Decision Tree Feature Importance:** A non-linear approach to capture complex interactions within the data.

### 3. Neural Network Modeling & Business Optimization
The selected features were used to train **Multilayer Perceptron (MLP) Classifiers**. The optimization process was deeply aligned with business objectives:
- Exhaustive hyperparameter tuning via `GridSearchCV`.
- In-depth analysis of **ROC Curves** and dynamic thresholding.
- **Business-driven evaluation:** The final model selection prioritized **Recall** over Accuracy. In the telecom sector, the financial cost of a false negative (losing a customer entirely) heavily outweighs the cost of a false positive (offering a retention discount to a loyal customer).

## 📄 Documentation & Insights
For a deep dive into the statistical reasoning, model architecture choices, and the final comparative analysis, please refer to the compiled documentation in `docs/technical_report.pdf`.