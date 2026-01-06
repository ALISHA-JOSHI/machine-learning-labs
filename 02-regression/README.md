# Lab 2 – Gradient Descent and Regression

## Overview
This lab develops **gradient descent** and applies it to **linear** and **nonlinear** regression. 
You start with simple synthetic functions, then build linear models for real datasets, and finally implement a nonlinear kernel regression for house prices. [file:57][file:58][file:59][file:56]

## Learning objectives
- Understand gradient descent for functions of one and multiple parameters. [file:57]
- Implement linear regression with one feature (univariate) and multiple features (multivariate). 
- Normalize features to speed up convergence of gradient descent. 
- Implement nonlinear kernel regression (Nadaraya–Watson estimator with a Gaussian kernel). 

## Contents
- `Lab-2-Part-A-Introduction-to-gradient-descent.ipynb`  
  Step‑by‑step gradient descent on scalar and vector-valued functions to observe convergence and the impact of the learning rate. 
- `Lab-2-Part-B-Linear-regression-with-one-feature.ipynb`  
  Univariate linear regression to predict food truck profit from city population, including data loading, visualization, cost function, gradient, and gradient descent. 
- `Lab-2-Part-C-Linear-regression-with-multiple-features.ipynb`  
  Multivariate linear regression to predict house prices from size and number of bedrooms, with feature normalization and vectorized gradient descent. 
- `Lab-2-Part-D-Nonlinear-regression.ipynb`  
  Nonlinear kernel regression (Gaussian kernel) for the same housing dataset, implementing the Nadaraya–Watson estimator and studying the effect of the kernel hyperparameter \(\gamma\). 

## Requirements
- Python 3.x
- Jupyter Notebook
- NumPy
- Matplotlib
- SciPy (for some utilities and data loading)
- `labutils/` helper module for Lab 2 visualizations (provided with the course materials) 

Install all dependencies with:
```bash
pip install -r requirements.txt

