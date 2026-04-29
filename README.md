# Credit Card Fraud Detection

This project detects fraudulent credit card transactions using **Machine Learning**.  
It uses **Logistic Regression** with **undersampling** to handle the highly imbalanced dataset.

## Project Overview

Credit card fraud detection is a classification problem where the goal is to identify whether a transaction is:

- **0** → Legitimate transaction
- **1** → Fraudulent transaction

Since fraudulent transactions are very rare compared to normal transactions, the dataset is highly imbalanced.  
To improve model performance, this project balances the data using **undersampling**.

## Dataset

The project uses the `creditcard.csv` dataset.

### Features
- Transaction features are already transformed in the dataset
- `Amount`
- `Time`
- `Class` target column

## Machine Learning Workflow

1. Import required libraries
2. Load the dataset
3. Explore the data
4. Check class imbalance
5. Separate legit and fraud transactions
6. Perform undersampling
7. Split data into training and testing sets
8. Train a Logistic Regression model
9. Evaluate accuracy

## Model Used

- **Logistic Regression**

## Why Undersampling?

The dataset is highly imbalanced, which can cause the model to bias toward legitimate transactions.  
Undersampling reduces the number of normal transactions so the model can learn from a balanced dataset.

## Steps Performed

- Loaded the dataset into a Pandas DataFrame
- Checked for missing values
- Analyzed transaction class distribution
- Created a balanced dataset with equal fraud and legit samples
- Split the data into features and target
- Trained and tested the model
- Calculated training and testing accuracy

## Results

The model is evaluated using **accuracy score** on both training and testing data.

> You can add your exact accuracy values here after running the notebook.

## Requirements

- Python 3.x
- NumPy
- Pandas
- scikit-learn

## Installation

```bash
pip install numpy pandas scikit-learn
