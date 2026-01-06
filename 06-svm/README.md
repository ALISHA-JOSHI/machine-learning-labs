i# Lab 6 – Support Vector Machines and Spam Classification

## Overview
This lab introduces **Support Vector Machines (SVMs)** using simple 2D datasets and then applies SVMs to build a practical **spam email classifier**. You explore linear vs. nonlinear decision boundaries and learn how to process raw text into features suitable for classification. 

## Learning objectives
- Train SVMs with linear and Gaussian (RBF) kernels on low‑dimensional datasets. 
- Build intuition about margin, support vectors, and the effect of the regularization parameter and kernel width. [file:65]
- Preprocess raw emails (normalization, tokenization, stemming) and map them to feature vectors. 
- Train and evaluate an SVM‑based spam filter on a real email dataset. 

## Contents
- `Lab-6-Part-A-Support-Vector-Machines.ipynb`  
  Experiments with SVMs on several 2D datasets (`lab5data1.mat`, etc.), visualizing decision boundaries and studying the effect of outliers and kernel parameters. 
- `Lab-6-Part-B-Spam-Classification.ipynb`  
  End‑to‑end spam classification pipeline: email preprocessing, vocabulary construction, feature extraction, and SVM training on a subset of the SpamAssassin corpus. 

## Requirements
- Python 3.x
- Jupyter Notebook
- NumPy
- Matplotlib
- SciPy (for loading `.mat` data and utilities)
- scikit‑learn (for SVM implementations)
- `stemming` library (`pip install stemming`) for email preprocessing. 

Install all dependencies with:
```bash
pip install -r requirements.txt

