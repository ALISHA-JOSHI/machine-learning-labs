# Lab 4 – Random Forest

## Overview
This lab implements a simplified **Random Forest** classifier using scikit‑learn decision trees and applies it to the university admission dataset.  You explore how random feature and sample selection, and the number of trees, affect classification performance. 

## Learning objectives
- Understand the idea of bagging and random feature selection in Random Forests. 
- Use `sklearn.tree.DecisionTreeClassifier` to train a single decision tree. 
- Implement a simple Random Forest by training multiple trees on random subsets of data and features. 
- Aggregate predictions from an ensemble via majority voting. 

## Contents
- `Lab-4-Random-Forest.ipynb`: Main notebook implementing and evaluating a simplified Random Forest on the university admission dataset. 

## Requirements
- Python 3.x
- Jupyter Notebook
- NumPy
- Matplotlib
- SciPy (for `stats.mode`)
- scikit‑learn (for `DecisionTreeClassifier`) 

Install all dependencies with:
```bash
pip install -r requirements.txt




***

```markdown
# Lab 5 – Regularized Linear and Logistic Regression

## Overview
This lab studies **regularization** and the **bias–variance trade‑off** using regularized linear and logistic regression. [file:62][file:63] You work with a one‑dimensional regression dataset and a nonlinear classification dataset, using training, validation, and test splits. 

## Learning objectives
- Implement regularized linear regression and examine underfitting vs. overfitting. 
- Use training, validation, and test sets to select and evaluate the regularization parameter \(\lambda\). 
- Implement regularized logistic regression for nonlinear decision boundaries. 
- Understand how regularization controls model complexity and improves generalization. 

## Contents
- `Lab-5-Part-A-Regularized-Linear-Regression.ipynb`  
  Regularized linear regression on a dam water‑level dataset, including data loading from `water-level-dataset.mat`, training/validation/test splits, learning curves, and selection of \(\lambda\). 
- `Lab-5-Part-B-Regularized-Logistic-Regression.ipynb`  
  Regularized logistic regression for classification with nonlinear features, using polynomial feature mapping and different regularization strengths. 

## Requirements
- Python 3.x
- Jupyter Notebook
- NumPy
- Matplotlib
- SciPy (for loading `.mat` data and utilities) 

Install all dependencies with:
```bash
pip install -r requirements.txt


