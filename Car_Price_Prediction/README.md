# 🚗 Car Price Prediction Using Machine Learning

## 📌 Project Overview

This project predicts the selling price of used cars based on their specifications using Machine Learning.

The project covers the complete Machine Learning workflow including data cleaning, exploratory data analysis (EDA), feature engineering, model building, evaluation and saving the trained model.

---

## 🎯 Objective

To build a Machine Learning model that can predict the selling price of a used car using features such as:

* Brand
* Model
* Year
* Kilometers Driven
* Fuel Type
* Seller Type
* Transmission
* Owner Type

---

## 📂 Dataset

**Dataset Name:** Car Details Dataset

### Features

* Brand
* Model
* Year
* Selling Price (Target Variable)
* Km Driven
* Fuel
* Seller Type
* Transmission
* Owner

---

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib
* Jupyter Notebook

---

## 📊 Project Workflow

1. Data Collection
2. Data Cleaning
3. Feature Engineering
4. Exploratory Data Analysis (EDA)
5. Label Encoding
6. Train-Test Split
7. Linear Regression Model
8. Random Forest Regressor
9. Model Evaluation
10. Model Comparison
11. Model Saving

---

## 🤖 Machine Learning Models

The following regression models were implemented:

* Linear Regression
* Random Forest Regressor

---

## 📈 Model Performance

### Linear Regression

* MAE: **244,903**
* RMSE: **601,046**
* R² Score: **0.369**

### Random Forest Regressor

* MAE: **178,423**
* RMSE: **584,807**
* R² Score: **0.402**

### Best Model

✅ **Random Forest Regressor**

---

## 📸 Project Screenshots

### Dataset Preview

![Dataset Preview](Screenshots/dataset_preview.png)

### Selling Price Distribution

![Selling Price Distribution](Screenshots/selling_price_distribution.png)

### Correlation Heatmap

![Correlation Heatmap](Screenshots/correlation_heatmap.png)

---

## 📁 Project Structure

```
Car_Price_Prediction/
│
├── notebook/
│   └── Car_Price_Prediction.ipynb
│
├── Screenshots/
│   ├── dataset_preview.png
│   ├── selling_price_distribution.png
│   └── correlation_heatmap.png
│
├── car_price_model.pkl
├── requirements.txt
└── README.md
```

---

## ▶️ How to Run

### Install Required Libraries

```bash
pip install -r requirements.txt
```

### Open Notebook

```
notebook/Car_Price_Prediction.ipynb
```

Run all cells to perform data analysis, train the model and generate predictions.

---

## 📌 Conclusion

The Random Forest Regressor achieved better performance compared to Linear Regression and was selected as the final model for predicting used car selling prices.

The trained model can be used to estimate car prices based on different vehicle features.

---

## 👨‍💻 Author

**Om Bhadade**

Data Science Intern – Oasis Infobyte

GitHub: https://github.com/ombhadade07-dotcom
