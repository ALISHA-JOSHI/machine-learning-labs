# Lab 7 – Neural Networks for Digit Recognition

## Overview
This lab implements a **feedforward neural network** from scratch to recognize handwritten digits (0–9) from image pixels. You begin with pre‑trained weights to practice feedforward prediction, then implement backpropagation and gradient descent to learn the network parameters yourself. 

## Learning objectives
- Load and visualize a high‑dimensional image dataset for multi‑class classification. 
- Implement feedforward propagation in a 3‑layer neural network (input, hidden, output). 
- Implement backpropagation to compute gradients of the network parameters. 
- Train a neural network with gradient descent and evaluate digit recognition accuracy. 

## Contents
- `Lab-7-Neural-Networks.ipynb`  
  Single notebook covering dataset loading, PCA visualization, helper functions, feedforward, backpropagation, and training on the digits dataset from `digits-dataset.mat`. 

## Requirements
- Python 3.x
- Jupyter Notebook
- NumPy
- Matplotlib
- SciPy (for loading `.mat` files)
- scikit‑learn (for PCA visualization via `sklearn.decomposition.PCA`) 

Install all dependencies with:
```bash
pip install -r requirements.txt

