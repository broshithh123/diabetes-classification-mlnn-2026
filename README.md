# diabetes-classification-mlnn-2026
Binary diabetes classification using Random Forest and XGBoost, comparing ChatGPT and Claude for data preprocessing, exploratory data analysis, model implementation, and performance evaluation.

# Binary Diabetes Classification Using Random Forest and XGBoost

## Project Overview

This project focuses on binary diabetes classification using two machine learning algorithms: Random Forest and XGBoost.

The assignment compares the data analysis, preprocessing, model implementation and model performance produced using two Generative AI tools: ChatGPT and Claude.

The aim is to investigate how effectively each AI tool supports the development of machine learning solutions and to compare their results.

## Repository Contents

This repository contains the following files:

| File | Description |
|---|---|
| `ChatGPT_code_1.ipynb` | Complete data analysis and machine learning implementation developed with ChatGPT. |
| `Claude_code.ipynb` | Complete data analysis and machine learning implementation developed with Claude. |
| `MLNN_assignment_data_2026A.xlsx` | Original Excel dataset used for the diabetes classification task. |
| `README.md` | Project overview and instructions for running the notebooks. |

## Important: Selecting the Dataset in Google Colab

**Please read this section before running either notebook.**

Both notebooks were developed to run in Google Colab. When executing the notebooks, you may be asked to upload or select the dataset using the Google Colab file-selection window.

The original Excel dataset is included in this GitHub repository:

`MLNN_assignment_data_2026A.xlsx`

Please follow these steps:

1. Download `MLNN_assignment_data_2026A.xlsx` from this repository to your computer.
2. Open the notebook you want to run in Google Colab.
3. Run the notebook cells from the beginning.
4. When the file-selection window appears, click **Choose Files**.
5. Select the downloaded `MLNN_assignment_data_2026A.xlsx` file from your computer.
6. Wait for the upload to finish.
7. Continue running the notebook cells.

**Important:** Select the Excel dataset provided in this repository when prompted. Both notebooks use this dataset as their input.

## Project Workflow

The project follows these main stages:

### 1. Dataset Inspection and Preprocessing

- Load and inspect the original Excel dataset.
- Examine the dataset structure, column names and data types.
- Investigate missing and inappropriate values.
- Check zero readings in relevant medical features.
- Investigate invalid values and duplicate records.
- Check the encoding and distribution of the target variable.
- Apply appropriate data-cleaning and preprocessing methods.

### 2. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset and its characteristics.

The analysis includes:

- Target class distribution and class imbalance.
- Distribution of input features.
- Identification and investigation of potential outliers.
- Correlation analysis between input features.
- Correlation heatmaps and other relevant visualisations.

### 3. Model Implementation

Two machine learning algorithms were implemented:

- Random Forest Classifier
- XGBoost Classifier

Both models were trained using the processed dataset.

### 4. Model Training and Hyperparameter Tuning

- Explore different train-test split fractions, including 80:20 and 70:30.
- Train baseline models.
- Perform hyperparameter tuning to improve model performance.
- Compare model results across different configurations.

### 5. Model Evaluation

The models were evaluated using relevant classification metrics:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

Relevant visualisations, including confusion matrices and ROC curves, were used to help interpret the results.

### 6. Comparison of ChatGPT and Claude

The two AI-generated workflows were compared in terms of:

- Dataset inspection and modification.
- Exploratory data analysis.
- Model implementation.
- Model evaluation and performance.
- Strengths, limitations and challenges encountered.

The comparison is based on the outputs produced by the respective notebooks.

## Technologies and Libraries

The project uses:

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## How to Run the Project

1. Download or clone this GitHub repository.
2. Open Google Colab.
3. Upload or open `ChatGPT_code_1.ipynb` or `Claude_code.ipynb`.
4. Run the notebook cells in order.
5. When prompted, select `MLNN_assignment_data_2026A.xlsx` from your computer.
6. Continue executing the cells to reproduce the data analysis, model training, evaluation and plots.

## Note

The two notebooks represent separate workflows developed using ChatGPT and Claude. Their preprocessing approaches and resulting model performance may differ.

The Excel file included in this repository is the original dataset supplied for the assignment.

All results and visualisations can be reproduced by executing the corresponding notebook with the supplied dataset.
