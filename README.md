# Multimodal Pneumonia Detection Using Chest X-ray Images and Radiology Reports

## Project Overview
This project focuses on multimodal pneumonia detection by combining chest X-ray images and radiology reports using deep learning techniques.

## Dataset
- Dataset: CheXpert Plus
- Source: [Official Dataset Source](ADD_DATASET_SOURCE_LINK)
- Task: Binary Pneumonia Classification (Normal vs Pneumonia)

## Methodology
The proposed approach combines visual and textual features using:

- DenseNet121 for chest X-ray image feature extraction.
- BioClinicalBERT for radiology report feature extraction.
- Multimodal feature fusion for pneumonia classification.

## Implementation
The complete implementation is provided in the Jupyter Notebook:

`thesis_implementation.ipynb`

The notebook includes:
- Dataset loading and preprocessing.
- Image and report processing.
- Feature extraction.
- Multimodal feature fusion.
- Model training and evaluation.
- Performance visualization.

## Evaluation Metrics
The model is evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

## Technologies Used
- Python
- PyTorch
- Scikit-learn
- DenseNet121
- BioClinicalBERT
- Pandas
- Matplotlib
- Seaborn

## Research Status
This repository contains the implementation and experimental progress of an ongoing undergraduate thesis project.
