# Lab 8 – K‑means Clustering and Image Compression

## Overview
This lab implements the **K‑means clustering** algorithm and applies it to both a simple 2D dataset and to **image compression**. You first build intuition for clustering on low‑dimensional points, then reduce the number of colors in an image by clustering pixels in color space. 

## Learning objectives
- Implement the core steps of the K‑means algorithm (cluster assignment and centroid update). 
- Understand how initialization and the number of clusters \(K\) affect the final solution. 
- Apply K‑means to group similar colors in an image. 
- Use the learned centroids to reconstruct a compressed image with fewer distinct colors. 

## Contents
- `Lab-8-K-means-Clustering.ipynb`  
  Single notebook that covers K‑means implementation on a toy 2D dataset and then on image pixels for color quantization and compression. 

## Requirements
- Python 3.x
- Jupyter Notebook
- NumPy
- Matplotlib
- SciPy or scikit‑image/Pillow for image loading (depending on the helper code supplied with the lab) 

Install all dependencies with:
```bash
pip install -r requirements.txt

