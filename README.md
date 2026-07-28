# 🌫️ PM2.5 Air Quality Prediction using Artificial Neural Networks (ANN)

## 📌 Project Overview

Air pollution is one of the major environmental challenges affecting human health worldwide. This project aims to predict **PM2.5 concentration** using an **Artificial Neural Network (ANN)** built with **TensorFlow/Keras**.

The project covers the complete machine learning pipeline, including data preprocessing, exploratory data analysis (EDA), feature engineering, model building, hyperparameter tuning, and performance evaluation.

---

## 🎯 Objective

To build a regression model capable of predicting **PM2.5 air pollution levels** from weather and environmental features.

---

## 📂 Dataset

**Dataset:** Beijing PM2.5 Air Quality Dataset

### Features

| Feature | Description |
|----------|-------------|
| year | Year |
| month | Month |
| day | Day |
| hour | Hour |
| DEWP | Dew Point |
| TEMP | Temperature |
| PRES | Atmospheric Pressure |
| cbwd | Combined Wind Direction |
| Iws | Cumulated Wind Speed |
| Is | Cumulated Hours of Snow |
| Ir | Cumulated Hours of Rain |

### Target Variable

- **PM2.5**

---

# 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- Keras Tuner
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Joblib

---

# 📊 Exploratory Data Analysis

The following analyses were performed:

- Missing Value Analysis
- Duplicate Check
- Data Distribution
- Correlation Analysis
- Target Variable Distribution

---

# ⚙️ Data Preprocessing

The following preprocessing steps were performed:

- Removed rows containing missing target values.
- Dropped unnecessary columns.
- One-Hot Encoding for categorical features.
- Standard Scaling of numerical features.
- Train-Test Split.

---

# 🧠 Artificial Neural Network Architecture

### Baseline ANN

Input Layer

↓

Dense Layer (ReLU)

↓

Dense Layer (ReLU)

↓

Output Layer (1 Neuron)

---

## Hyperparameter Tuning

The ANN model was optimized using **Keras Tuner (Random Search)**.

Hyperparameters tuned:

- Number of neurons
- Learning rate
- Activation function
- Dropout rate
- Hidden layer configuration

---

# 📈 Model Evaluation

The following evaluation metrics were used:

- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

---

# 🏆 Results

## Baseline ANN

| Metric | Value |
|---------|-------|
| MSE | 2847.78 |
| MAE | 36.53 |
| RMSE | 53.36 |
| R² Score | 0.6535 |

---

## Hyperparameter Tuned ANN

| Metric | Value |
|---------|-------|
| MSE | 1792.44 |
| MAE | 28.17 |
| RMSE | 42.34 |
| R² Score | 0.7819 |

---

## Tuned ANN + Dropout

| Metric | Value |
|---------|-------|
| MSE | 1808.14 |
| MAE | 27.88 |
| RMSE | 42.52 |
| R² Score | 0.7800 |

---

# 📊 Performance Comparison

| Model | MSE | MAE | RMSE | R² |
|------|------:|------:|------:|------:|
| Baseline ANN | 2847.78 | 36.53 | 53.36 | 0.6535 |
| Hyperparameter Tuned ANN | **1792.44** | 28.17 | **42.34** | **0.7819** |
| Tuned ANN + Dropout | 1808.14 | **27.88** | 42.52 | 0.7800 |

---

# 📉 Visualizations

The project includes:

- Distribution of PM2.5
- Correlation Heatmap
- Training vs Validation Loss
- Actual vs Predicted Plot
- Residual Plot

---

# 📁 Project Structure

```
PM25-Air-Quality-Prediction-ANN/

│── PM25_ANN.ipynb
│── README.md
│── requirements.txt
│── scaler.pkl
│── encoder.pkl
│── pm25_prediction.keras
│── images/
│   ├── loss_curve.png
│   ├── actual_vs_predicted.png
│   └── residual_plot.png
```

---

# 🚀 How to Run

## Clone Repository

```bash
git clone https://github.com/yourusername/PM25-Air-Quality-Prediction-ANN.git
```

## Move into Project

```bash
cd PM25-Air-Quality-Prediction-ANN
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Open Notebook

```bash
jupyter notebook
```

Run all notebook cells sequentially.

---

# 📌 Future Improvements

- Deploy using FastAPI
- Create a React Frontend
- Deploy on Render/Vercel
- Compare ANN with XGBoost
- Experiment with Deep Neural Networks
- Apply Feature Selection Techniques

---

# 📚 Key Learning Outcomes

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- One-Hot Encoding
- Feature Scaling
- Artificial Neural Networks
- Hyperparameter Tuning
- TensorFlow/Keras
- Model Evaluation
- Regression Analysis

---

# 🎓 Conclusion

This project demonstrates an end-to-end deep learning workflow for predicting PM2.5 air pollution levels using Artificial Neural Networks.

A baseline ANN model was first developed and evaluated. Hyperparameter tuning using **Keras Tuner** significantly improved model performance, increasing the **R² score from 0.6535 to 0.7819** while reducing prediction errors.

An additional experiment using **Dropout regularization** was conducted to reduce overfitting. Although it slightly improved the Mean Absolute Error (MAE), it did not improve the overall R² score or RMSE. Therefore, the hyperparameter-tuned ANN was selected as the final model.

This project demonstrates practical skills in deep learning, data preprocessing, regression modelling, model optimization, and performance evaluation using TensorFlow/Keras.

---

# 👨‍💻 Author

**Sagar Pravin Sapkale**

Electronics and Computer Engineering Student

Aspiring AI Engineer | Machine Learning | Deep Learning | Python

GitHub: https://github.com/yourusername

LinkedIn: https://linkedin.com/in/yourprofile

