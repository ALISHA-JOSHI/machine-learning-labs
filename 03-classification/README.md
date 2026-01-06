# Lab 3 – Classification with Logistic Regression and kNN

## Overview
This lab introduces **supervised classification** using logistic regression and k‑nearest neighbours (kNN) on two real datasets. [file:61][file:60] You first predict university admission decisions from exam scores, then classify microchips as accepted or rejected based on test results. 

## Learning objectives
- Implement and train a logistic regression classifier for binary classification. 
- Visualize 2D classification data and decision boundaries. 
- Implement k‑nearest neighbours classification and understand the role of \(k\). 
- Evaluate and compare different classification models qualitatively. 

## Contents
- `Lab-3-Part-A-Classification-with-logistic-regression.ipynb`  
  Logistic regression to predict whether a student is admitted based on two exam scores, including data loading, visualization, hypothesis, cost, gradient, gradient descent, and probability predictions. 
- `Lab-3-Part-B-Classification-with-kNN.ipynb`  
  kNN classifier to decide whether microchips pass quality assurance based on two test results, with data loading, visualization, distance computation, neighbour search, and majority voting. 

## Requirements
- Python 3.x
- Jupyter Notebook
- NumPy
- Matplotlib
- (Optional) SciPy or helper modules included with the course for plotting utilities 

Install all dependencies with:
```bash
pip install -r requirements.txt

