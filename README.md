# Comparative Analysis of Transfer Learning-Based CNN Architectures for Multi-Class Leukemia Cell Classification

A controlled comparative study of three transfer learning-based CNN architectures — **EfficientNetB0**, **MobileNetV3-Large**, and **DenseNet121** — for four-class classification of Acute Lymphoblastic Leukemia (ALL) cells from peripheral blood smear (PBS) images.

## Overview

All three models were trained under an identical two-stage transfer learning protocol (frozen feature extraction followed by fine-tuning) and evaluated with an identical metric suite — accuracy, precision, recall, F1-score, and one-vs-rest ROC-AUC — on the same dataset split. Model interpretability was assessed using occlusion sensitivity analysis, and a computational efficiency comparison (parameter count, model size, inference latency) was performed across all three architectures.

## Dataset

Segmented Acute Lymphoblastic Leukemia (ALL) peripheral blood smear image dataset (Kaggle: `mehradaria/leukemia`), originally constructed by Ghaderzadeh et al. (2022). 3,256 images across four classes: **Benign, Early, Pre, Pro**.

## Results Summary

| Model | Test Accuracy | Mean ROC-AUC | Inference Latency (ms/image) |
|---|---|---|---|
| EfficientNetB0 | 95.47% | 0.9984 | 703.63 |
| MobileNetV3-Large | 94.40% | 0.9947 | 418.76 |
| DenseNet121 | 92.46% | 0.9956 | 415.60 |

## Repository Structure

├── notebooks/
│ ├── Efficient_Leukemia.ipynb # EfficientNetB0 training & evaluation
│ ├── MobileNetV3_Leukemia.ipynb # MobileNetV3-Large training & evaluation
│ ├── DenseNet121_Leukemia.ipynb # DenseNet121 training & evaluation
│ └── Model_Comparison.ipynb # Cross-model comparison and efficiency analysis
├── models/
│ ├── efficientnet_leukemia.keras
│ ├── mobilenetv3_leukemia.keras
│ └── densenet121_leukemia.keras
├── paper/
│ └── Leukemia_cnn_research_paper.pdf
├── requirements.txt
├── LICENSE
└── README.md


## Setup

```bash
pip install -r requirements.txt
```

Each notebook was developed and run on Google Colab (NVIDIA T4 GPU, TensorFlow 2.20.0, mixed precision enabled).

## Author

Mehak Arora
