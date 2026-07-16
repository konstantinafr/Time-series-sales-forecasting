# 📈 Time Series Sales Forecasting

A Machine Learning and Deep Learning project for **multi-step sales forecasting** using historical daily sales data.

The project compares three forecasting approaches under identical experimental conditions:

- Linear Regression
- SimpleRNN
- GRU (Gated Recurrent Unit)

The objective is to predict the **next 7 days of sales** using the **previous 30 days** of historical observations.

---

# Project Overview

In this project, historical daily sales data are transformed into sliding windows and used to train three different forecasting models. Their predictive performance is then evaluated and compared using standard regression metrics.

---

# Objectives

- Explore and preprocess time series sales data.
- Transform the dataset using sliding windows.
- Develop multiple forecasting models.
- Compare Machine Learning and Deep Learning approaches.
- Evaluate forecasting performance using standard regression metrics.

---

# Dataset

The dataset contains historical daily sales observations.

## Data Preprocessing

The preprocessing includes:

- Missing value handling
- Daily aggregation
- Datetime indexing
- Train/Test split
- Min-Max Scaling (for neural networks)
- Sliding Window generation

Each training sample consists of:

| Input | Output |
|-------|--------|
| Previous 30 days | Next 7 days |

---

# Forecasting Models

## 1. Linear Regression

A multi-output Linear Regression model was trained using the same 30-day sliding windows as the neural networks.

Each window was reshaped into a feature vector, allowing the model to predict seven future days simultaneously.

---

## 2. SimpleRNN

A Simple Recurrent Neural Network was implemented using TensorFlow/Keras.

Training configuration:

- Adam Optimizer
- Mean Squared Error (MSE)
- Early Stopping
- Validation Split

---

## 3. GRU

A Gated Recurrent Unit (GRU) network was implemented using the same architecture and training strategy as the SimpleRNN model.

This allows a fair comparison where the only architectural difference is the recurrent layer itself.

---

# Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

---

# Results

| Model | MAE | RMSE | MAPE |
|------|------:|------:|------:|
| Linear Regression | **38.58** | **48.65** | **2.52%** |
| SimpleRNN | 50.64 | 64.59 | 3.29% |
| GRU | 53.22 | 67.34 | 3.43% |

The Linear Regression model achieved the best forecasting performance on the selected dataset, outperforming both recurrent neural network architectures.

These findings demonstrate that increasing model complexity does not necessarily improve forecasting accuracy when the underlying temporal relationships can be effectively captured by a simpler linear model.

---

# Visual Results

## Sales Trend

![Sales Trend](images/sales_trend.png)

---

## Forecast Comparison

![Forecast Comparison](images/forecast_comparison.png)

---

# Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow/Keras
- Jupyter Notebook

---
