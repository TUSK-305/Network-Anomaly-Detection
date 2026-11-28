# Network Anomaly Detection Using Machine Learning

## Overview

This project implements a machine learning-based approach
to detect anomalous network traffic using the UNSW-NB15
dataset.

Three anomaly detection algorithms were trained, evaluated,
compared, and optimized:

- Isolation Forest
- Local Outlier Factor (LOF)
- One-Class SVM

## Project Features

- Network traffic analysis and visualization
- Data preprocessing and feature transformation
- Model training and performance comparison
- Hyperparameter and threshold optimization
- Network anomaly detection
- Security alert generation
- Performance evaluation and results visualization

## Final Results

Performance on the clean test dataset:

| Model | Accuracy | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|
| Isolation Forest | 73.41% | 80.66% | 75.88% | 78.05% |
| Local Outlier Factor | 69.92% | 83.11% | 74.13% | 79.56% |
| One-Class SVM | 70.26% | 88.83% | 75.60% | 82.66% |

Isolation Forest was selected as the final model based
on its F1-Score, accuracy, and prediction efficiency.

## Project Structure

```text
Network-Anomaly-Detection/
├── dataset/
├── models/
├── notebooks/
├── results/
├── requirements.txt
├── .gitignore
└── README.md
```

## Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Download the UNSW-NB15 training and testing datasets
and place them inside the `dataset/` directory.

Run the notebooks in numerical order from 01 to 06.

## Dataset

UNSW-NB15 Dataset:

https://research.unsw.edu.au/projects/unsw-nb15-dataset

The original and processed datasets are excluded
from this repository.

## Limitations

This project is an experimental anomaly detection
prototype. Further validation and optimization are
required before production deployment.