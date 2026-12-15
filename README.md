# MachineGuard AI – Predictive Maintenance

## Machine Failure Detection Using Machine Learning

MachineGuard AI is a machine learning project that predicts potential machine failures using operational and sensor-related data. The goal is to explore predictive maintenance through data analysis and classification techniques.

## Project Overview

- **Project Type:** Supervised Machine Learning
- **Problem Type:** Binary Classification
- **Algorithm:** Random Forest Classifier
- **Dataset:** AI4I 2020 Predictive Maintenance Dataset
- **Target Variable:** Machine failure

## Dataset Features

The project uses machine operating parameters such as:

- Air Temperature
- Process Temperature
- Rotational Speed
- Torque
- Tool Wear
- Product Type

Target classes:
- 0 – No Failure
- 1 – Machine Failure

## Project Workflow

1. Data Collection
2. Exploratory Data Analysis (EDA)
3. Data Cleaning and Preprocessing
4. Feature Selection
5. Train, Validation and Test Split
6. Random Forest Model Training
7. Threshold Selection using Validation Data
8. Model Evaluation
9. Feature Importance Analysis

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

The notebook generates the evaluation results when executed.

## Key Learning Outcomes

- Understanding an end-to-end machine learning workflow.
- Performing exploratory data analysis.
- Handling imbalanced classification datasets.
- Training and evaluating a Random Forest classifier.
- Understanding precision, recall and F1-score.
- Interpreting feature importance.

## Dataset Source

UCI Machine Learning Repository:

AI4I 2020 Predictive Maintenance Dataset  
https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset

## How to Run

1. Download the notebook from this repository.
2. Open Google Colab.
3. Upload `MachineGuard_AI_Final_Colab.ipynb`.
4. Upload the dataset file `ai4i2020.csv` when required.
5. Run all cells sequentially.

## Limitations

- The dataset contains an imbalanced target variable.
- The model may miss some actual machine failures.
- Results are based on the available dataset and test split.
- Real-world industrial validation has not been performed.

**Note:** This project is developed for educational and learning purposes. It is not intended for deployment in safety-critical industrial environments.

---

Developed as a Machine Learning project using Python and Scikit-learn.
