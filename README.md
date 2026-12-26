# Hotel Booking Prediction Using SQL, Regression and Classification

## Project Overview

This project uses SQL and Machine Learning to analyze hotel booking data and solve two predictive problems: predicting hotel booking prices and identifying potential booking cancellations.

The project combines SQL-based data extraction, data preprocessing, regression, classification and model evaluation using Python.

## Objectives

- Extract hotel booking data using SQL queries.
- Clean and preprocess the dataset.
- Predict Average Daily Rate (ADR) using regression.
- Predict booking cancellations using classification.
- Compare multiple machine learning algorithms.
- Evaluate model performance using appropriate metrics.

## Dataset

**Hotel Booking Demand Dataset**

Source: https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand

The dataset contains hotel reservation information, customer details, booking lead time, room prices and cancellation status.

## Technologies Used

- Python
- Jupyter Notebook
- SQLite
- SQL
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Models

### Regression

Target variable: `adr`

1. Linear Regression
2. Random Forest Regressor

Evaluation metrics:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Classification

Target variable: `is_canceled`

1. Logistic Regression
2. Random Forest Classifier

Evaluation metrics:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Project Workflow

1. Dataset collection
2. SQLite database creation
3. SQL-based data extraction
4. Data cleaning and preprocessing
5. Train/test splitting (80:20)
6. Regression model development
7. Classification model development
8. Model evaluation and comparison
9. Result visualization

## Project Structure

```text
Hotel_Booking_Prediction_ML/
│
├── data/
├── database/
├── notebooks/
│   └── Hotel_Booking_Prediction.ipynb
├── src/
├── outputs/
├── README.md
└── requirements.txt
```

## Model Evaluation Results

Actual test-set results will be added after running the notebook.

### Regression Results

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | To be updated | To be updated | To be updated |
| Random Forest Regressor | To be updated | To be updated | To be updated |

### Classification Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Logistic Regression | To be updated | To be updated | To be updated | To be updated |
| Random Forest Classifier | To be updated | To be updated | To be updated | To be updated |

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Hotel_Booking_Prediction_ML.git
```

### 2. Navigate to the project folder

```bash
cd Hotel_Booking_Prediction_ML
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the dataset

Download the Hotel Booking Demand dataset from Kaggle and place `hotel_bookings.csv` inside the `data` folder.

### 5. Run Jupyter Notebook

```bash
jupyter lab
```

Open `notebooks/Hotel_Booking_Prediction.ipynb` and execute the cells in order. The notebook creates the SQLite database, extracts the modeling data through SQL and trains the predictive models.

## Conclusion

This project demonstrates the practical application of SQL and Machine Learning in the hospitality industry. Regression is used to estimate hotel booking prices, while classification predicts booking cancellations. Comparing different algorithms helps identify suitable models based on their actual evaluation results.

## Author

**Shaik Suhail**

GitHub: https://github.com/Suhail7893