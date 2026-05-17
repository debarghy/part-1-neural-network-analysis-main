# Customer Churn Prediction using Neural Networks

![Python](https://img.shields.io/badge/Python-3.11-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange)
![Google Colab](https://img.shields.io/badge/Platform-Google%20Colab-yellow)
![Status](https://img.shields.io/badge/Status-Completed-green)

---

# Project Overview

This project focuses on predicting customer churn using a simple Feed Forward Neural Network (FNN).  
The model was built using TensorFlow/Keras and trained on a structured customer dataset.

The main aim of this project was to understand:
- Neural Network Fundamentals
- Forward Propagation
- Backpropagation
- Activation Functions
- Loss Calculation
- Hyperparameter Tuning

The complete project was implemented using Python in Google Colab.

---

# What is Customer Churn?

Customer churn means when a customer stops using a company's services.

Predicting churn is important because businesses can identify customers who may leave and take actions to retain them.

In this project, a neural network model was built to predict whether a customer will churn or not based on customer-related features.

---

# Dataset Information

The dataset contains:
- 2000 rows
- 17 columns

Each row represents one customer.

## Features Used

| Feature Name | Description |
|---|---|
| `region` | Customer region |
| `plan_type` | Subscription plan type |
| `contract_type` | Contract duration |
| `payment_method` | Payment mode |
| `tenure_months` | Customer tenure |
| `monthly_charges_inr` | Monthly bill amount |
| `avg_login_days_per_month` | Login frequency |
| `support_tickets_last_90_days` | Support complaints |
| `payment_delay_days` | Average payment delay |
| `data_usage_gb` | Data usage |
| `satisfaction_score` | Customer satisfaction score |
| `last_complaint_days_ago` | Last complaint timing |
| `discount_percent` | Discount percentage |
| `autopay_enabled` | Autopay enabled or not |
| `referral_count` | Referral count |

## Target Variable

| Value | Meaning |
|---|---|
| 0 | Customer Retained |
| 1 | Customer Churned |

---

# Dataset Observation

One important observation from the dataset is that it is highly imbalanced.

Out of 2000 customers:
- Most customers did not churn
- Only a very small percentage actually churned

Because of this imbalance, accuracy alone is not always the best evaluation metric.

---

# Steps Followed

## 1. Importing Libraries

The following libraries were used:
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow/Keras

---

## 2. Exploratory Data Analysis (EDA)

Performed:
- Dataset shape analysis
- Data type checking
- Missing value checking
- Statistical summary
- Target variable distribution analysis

A countplot was used to visualize the churn distribution.

---

## 3. Data Preprocessing

The following preprocessing steps were performed:

- Removed `customer_id` column
- Encoded categorical columns using LabelEncoder
- Split dataset into features and target
- Applied train-test split (80-20)
- Used StandardScaler for feature scaling

Feature scaling was important because neural networks perform better when features are on a similar scale.

---

## 4. Neural Network Model Building

A Sequential neural network model was built using Keras.

## Model Architecture

| Layer | Configuration |
|---|---|
| Input Layer | Input Features |
| Hidden Layer 1 | 32 Neurons + ReLU |
| Hidden Layer 2 | 16 Neurons + ReLU |
| Output Layer | 1 Neuron + Sigmoid |

## Loss Function
Binary Crossentropy

## Optimizer
Adam Optimizer

---

## 5. Model Training

The model was trained using:
- Epochs: 30
- Batch Size: 32
- Validation Split: 20%

Training and validation accuracy/loss were monitored during training.

---

## 6. Model Evaluation

The following evaluation methods were used:
- Accuracy Score
- Loss
- Confusion Matrix
- Classification Report

The following visualizations were generated:
- Accuracy Curve
- Loss Curve
- Confusion Matrix Heatmap

---

# Hyperparameter Experiments

Three experiments were performed using different model configurations.

| Experiment | Hidden Layers | Neurons | Activation Function | Epochs | Batch Size | Test Accuracy |
|---|---|---|---|---|---|---|
| Experiment 1 | 1 | 16 | ReLU | 20 | 32 | 98.25% |
| Experiment 2 | 2 | 32-16 | ReLU | 30 | 32 | 97.50% |
| Experiment 3 | 2 | 64-32 | Tanh | 50 | 16 | 97.50% |

## Experiment Observation

Experiment 1 achieved the highest accuracy even though it was the simplest architecture.

This may be because:
- the dataset is relatively small,
- and the dataset is highly imbalanced.

Simpler models sometimes generalize better on smaller datasets.

---

# Libraries Required

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
tensorflow
```

Install using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
```

---

# How to Run the Project

## Step 1
Clone or download this repository.

## Step 2
Upload the dataset file:
```text
customer_churn_nn.csv
```

to your working directory or Google Colab.

## Step 3
Open:
```text
notebook.ipynb
```

and run all cells sequentially.

---

# Observations and Learning

Some important things learned from this project:

- Neural networks require proper preprocessing before training.
- Feature scaling improves model performance.
- Categorical features must be encoded before model training.
- Simpler architectures can sometimes outperform deeper models.
- Accuracy is not always reliable for imbalanced datasets.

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

# Files Included

| File Name | Description |
|---|---|
| `notebook.ipynb` | Main project notebook |
| `README.md` | Project documentation |
| `requirements.txt` | Required libraries |
| `results/` | Output graphs and comparison tables |

---

# Conclusion

This project provided practical understanding of:
- Feed Forward Neural Networks
- Model Training
- Backpropagation
- Hyperparameter Tuning
- Neural Network Evaluation

The experiments helped analyze how different neural network configurations affect model performance and learning behavior.

Author name - Debarghya Bhattacharya BitSom_BA_2511213