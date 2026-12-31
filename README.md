# Iris Dataset PCA Visualization

This project demonstrates how to perform Principal Component Analysis (PCA) on the classic Iris dataset to reduce its dimensionality from 4 features to 2, and then visualizes the projected data in a 2D scatter plot.

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Requirements](#requirements)
- [Results](#results)

## Project Overview
The Iris dataset contains 3 classes of 50 instances each, where each class refers to a type of iris plant. Since the dataset has 4 features (sepal length, sepal width, petal length, and petal width), it cannot be easily visualized in its raw form. We apply PCA to project the 4-dimensional data into 2 principal components while retaining as much variance as possible.

## Dataset
We use the **Iris plants dataset** from `sklearn.datasets`:
- **Features**: Sepal Length, Sepal Width, Petal Length, Petal Width
- **Target Classes**: 
  - `setosa` (Red)
  - `versicolor` (Green)
  - `virginica` (Orange)

## Methodology
1. **Data Loading**: Load the Iris dataset using Scikit-Learn.
2. **Dimensionality Reduction**: Apply `PCA(n_components=2)` to transform the feature matrix `X` into a 2D representation `y_means`.
3. **Visualization**: Plot the 2D projected samples using `matplotlib.pyplot`, coloring the points by their ground-truth labels to evaluate how well the classes separate in lower-dimensional space.

## Requirements
- `numpy`
- `scikit-learn`
- `matplotlib`
