Iris Dataset Exploratory Data Analysis (EDA)
Overview

This project performs a comprehensive exploratory data analysis (EDA) on the classic Iris dataset, one of the most widely used datasets for data science and machine learning experimentation. Using Python, Pandas, Matplotlib, and Seaborn, the analysis explores feature distributions, correlations, and inter-species differences to build an intuitive understanding of the dataset.

Aim

To explore and visualize the characteristics of the Iris dataset and uncover relationships between sepal and petal measurements across different species.

Description

The notebook performs the following EDA tasks:

Loads and inspects the Iris dataset (shape, data types, summary statistics).

Analyzes class distribution across the three Iris species.

Visualizes feature distributions using histograms and KDE.

Examines outliers through boxplots.

Identifies feature relationships using pairplots and scatterplots.

Computes correlation between numerical features and visualizes it through a heatmap.

Calculates species-wise mean values for all numerical features.

These analyses collectively provide a strong foundation for classification tasks or further statistical modeling.

Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Key Steps in the Analysis

Initial Data Inspection

df.head()

df.info()

df.describe()

Class distribution using value_counts()

Visualization Techniques

Histograms for feature distributions

Boxplots for outlier detection

Pairplots for relationship discovery

Heatmaps for correlation analysis

Scatterplots focused on petal features

Statistical Summary

Grouped means by species

Correlation among numeric variables

Visual Outputs

Distribution plots for all numerical features

Horizontal boxplot summarizing feature variability

KDE-based pairplot with species coloring

Correlation matrix heatmap

Scatterplot (petal_length vs petal_width)
