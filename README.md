# Neural Network Fundamentals and Training Behavior Analysis

![Python](https://img.shields.io/badge/Python-3.11-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-DeepLearning-orange)
![Google Colab](https://img.shields.io/badge/GoogleColab-Notebook-yellow)
![Status](https://img.shields.io/badge/Project-Completed-green)

---

## Project Overview

This project was developed as part of Module 5 – Applied Neural Networks, Computer Vision, NLP, and AI Solution Design.

The objective of this project is to build a Feed Forward Neural Network (FNN) model to predict customer churn and analyze how neural networks learn using:
- Forward Propagation
- Backpropagation
- Loss Calculation
- Weight Updates
- Hyperparameter Tuning

The implementation was completed using Python, TensorFlow/Keras, and Google Colab.

---

# Dataset Information

## Dataset Name
Customer Churn Neural Network Dataset

## Target Variable
`churn`

| Value | Meaning |
|---|---|
| 0 | Customer Retained |
| 1 | Customer Churned |

## Dataset Source
https://drive.google.com/drive/folders/1akV6po4Nrgkc3yQrJkzA6cJlV-wBvUYs?usp=sharing

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Handling |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Preprocessing and Evaluation |
| TensorFlow/Keras | Neural Network Implementation |
| Google Colab | Development Environment |

---

# Tasks Performed

## Task 1 — Dataset Understanding

Performed:
- Dataset exploration
- Shape analysis
- Missing value check
- Statistical summary
- Target variable distribution visualization

### Observation
The dataset contains both categorical and numerical features related to customer behavior and service usage.

---

## Task 2 — Data Preprocessing

Performed:
- Removed unnecessary identifier column
- Handled missing values
- Encoded categorical variables
- Applied feature scaling
- Train-test split

### Techniques Used
- Label Encoding
- StandardScaler
- Train-Test Split

---

## Task 3 — Neural Network Model Building

A Feed Forward Neural Network was built using TensorFlow/Keras.

### Model Architecture

| Layer | Details |
|---|---|
| Input Layer | Input Features |
| Hidden Layer 1 | 32 Neurons + ReLU |
| Hidden Layer 2 | 16 Neurons + ReLU |
| Output Layer | 1 Neuron + Sigmoid |

### Optimizer
Adam Optimizer

### Loss Function
Binary Crossentropy

---

## Task 4 — Model Training and Evaluation

### Evaluation Metrics Used
- Accuracy
- Loss
- Confusion Matrix
- Classification Report

### Visual Outputs
- Accuracy Graph
- Loss Graph
- Confusion Matrix

### Result Interpretation
The neural network successfully learned customer churn patterns and achieved good classification performance on testing data.

---

## Task 5 — Hyperparameter Experimentation

Three experiments were performed by changing:
- Hidden Layers
- Number of Neurons
- Activation Functions
- Epochs
- Batch Size

### Experiment Summary

| Experiment | Hidden Layers | Neurons | Activation | Epochs | Batch Size |
|---|---|---|---|---|---|
| Experiment 1 | 1 | 16 | ReLU | 20 | 32 |
| Experiment 2 | 2 | 32-16 | ReLU | 30 | 32 |
| Experiment 3 | 2 | 64-32 | Tanh | 50 | 16 |

### Observation
Different hyperparameter configurations affected the overall learning performance and testing accuracy of the model.

---

## Task 6 — Final Reflection

### Role of Weights and Biases
Weights help the neural network learn relationships between input features and outputs.
Biases help shift activation values for better learning flexibility.

### Why Activation Functions Are Required
Activation functions introduce non-linearity into the network and allow the model to learn complex patterns.

### Learning Rate Impact
- High learning rate can make training unstable.
- Low learning rate can slow down convergence.

### Underfitting vs Overfitting
Validation accuracy and validation loss were monitored to analyze model generalization and detect underfitting or overfitting.

---

# Repository Structure

```text
part-1-neural-network-analysis/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
│
└── results/
    ├── model_comparison_table.csv
    ├── model_comparison_table.png
    └── evaluation_outputs.png
```

---

# How to Run the Project

## Step 1 — Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Step 2 — Open Notebook

Open:

```text
notebook.ipynb
```

in:
- Google Colab
OR
- Jupyter Notebook

---

## Step 3 — Run All Cells

Run all notebook cells sequentially.

---

# Conclusion

This project provided practical understanding of:
- Neural Network Fundamentals
- Forward Propagation
- Backpropagation
- Activation Functions
- Hyperparameter Tuning
- Model Evaluation Techniques

The experiments demonstrated how neural network configurations impact learning behavior and prediction performance.

AUTHOR NAME - Debarghya Bhattacharya Bitsom_BA_2511213
