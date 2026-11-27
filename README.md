# 📊 Machine Learning & Data Visualization Lab

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.x-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20%7C%20DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

An end-to-end academic and practical portfolio documenting experiments completed across the **Machine Learning (ML) Lab** and **Data Visualization (DV) Lab**. This repository integrates statistical modeling, unsupervised clustering, automated scikit-learn classification pipelines, ETL transformations, relational data modeling, and interactive Business Intelligence dashboards[cite: 1, 2, 10, 11, 12, 13, 14, 15, 16, 17].

---

## 📑 Table of Contents
1. [Project Overview & Objectives](#-project-overview--objectives)
2. [Repository Architecture](#-repository-architecture)
3. [Comprehensive Technology Stack](#-comprehensive-technology-stack)
4. [Part 1: Machine Learning Lab (`ML-Lab/`)](#-part-1-machine-learning-lab-ml-lab)
   - [Experiment 1: Iris Dataset Clustering (K-Means & PCA)](#experiment-1-iris-dataset-clustering-using-k-means--pca)
   - [Experiment 2: House Price Tier Classification (Logistic Regression)](#experiment-2-house-price-tier-classification-using-logistic-regression)
5. [Part 2: Data Visualization Lab (`DV-Lab/`)](#-part-2-data-visualization-lab-dv-lab)
   - [BI Architecture & Workflow](#bi-architecture--workflow)
   - [Detailed Breakdown of Power BI Experiments (`Experiment 1` – `8`)](#detailed-breakdown-of-power-bi-experiments-experiment-1--8)
6. [Environment Setup & Execution Guide](#-environment-setup--execution-guide)

---

## 🎯 Project Overview & Objectives

* **Machine Learning Lab (`ML-Lab/`):** Focuses on building reproducible, leak-free machine learning workflows in Python—spanning unsupervised pattern discovery (K-Means clustering + Principal Component Analysis) and supervised binary classification (Logistic Regression with heterogeneous feature preprocessing).
* **Data Visualization Lab (`DV-Lab/`):** Focuses on transforming raw datasets into executive-ready interactive reports using Microsoft Power BI Desktop, covering Power Query ETL, star-schema data modeling, DAX measures, and visual storytelling[cite: 10, 11, 12, 13, 14, 15, 16, 17].

---

## 🗂️ Repository Architecture

```text
├── ML-Lab/
│   ├── Iris_KMeans_Clustering.ipynb          # Unsupervised ML: Standardization, K-Means, Elbow Method & PCA
│   ├── House_Price_Classification.ipynb      # Supervised ML: ColumnTransformer Pipeline & Logistic Regression
│   └── house_price_dataset.csv               # Tabular housing dataset (15,025 records × 18 attributes)
│
├── DV-Lab/
│   ├── Experiment 1.pbix                     # Power BI Report: Data Ingestion & Foundational Charts
│   ├── Experiment 2.pbix                     # Power BI Report: Power Query ETL & Data Transformation
│   ├── Experiment 3.pbix                     # Power BI Report: Relational Data Modeling & Schemas
│   ├── Experiment 4.pbix                     # Power BI Report: Multi-Visual KPI & Slicer Dashboard
│   ├── Experiment 5.pbix                     # Power BI Report: Custom DAX Measures & Calculated Columns
│   ├── Experiment 6.pbix                     # Power BI Report: Categorical & Segment Performance
│   ├── Experiment 7.pbix                     # Power BI Report: Time-Series & Drill-Down Reporting
│   └── Experiment 8.pbix                     # Power BI Report: End-to-End Executive Dashboard
│
└── README.md                                 # Master technical documentation
