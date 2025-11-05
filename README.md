# Retail Sales Prediction Project

## Project Overview

This project analyzes retail transaction data and builds machine learning models to predict the total amount of sales transactions. The analysis includes exploratory data analysis (EDA), feature engineering, and model comparison between Linear Regression and XGBoost Regressor.

## Dataset

The project uses a synthetic retail dataset (`retail_data_synthetic_50k.xlsx`) containing 50,000 transactions with the following features:
- Transaction details (ID, Date, Quantity, Unit_Price, Discount, Total_Amount)
- Customer demographics (Customer_ID, Gender, Age)
- Product information (Category)
- Store information (Store_Region, Online_Or_Offline)
- Payment information (Payment_Method)

## Features

- **Data Inspection**: Comprehensive data quality checks and missing value analysis
- **Exploratory Data Analysis**: Statistical analysis, visualizations, and correlation analysis
- **Feature Engineering**: Date-based features (Day of Week, Weekend Flag, Season)
- **Model Building**: 
  - Linear Regression (baseline model)
  - XGBoost Regressor (ensemble model)
- **Model Evaluation**: R², MAE, MSE, and RMSE metrics
- **Visualizations**: Actual vs Predicted plots, residual plots, feature importance

## Model Performance

The XGBoost Regressor significantly outperforms Linear Regression:

| Model | R² | MAE | MSE | RMSE |
|-------|----|----|-----|------|
| Linear Regression | 0.859 | 232.24 | 100,099 | 316.38 |
| XGBoost Regressor | 0.9997 | 10.15 | 204.08 | 14.29 |

## Setup Instructions

### Prerequisites

- Python 3.7 or higher
- Jupyter Notebook or JupyterLab

### Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd "Git Hub"
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Download the dataset:
   - Place `retail_data_synthetic_50k.xlsx` in the project root directory
   - Note: The dataset file is not included in this repository due to size constraints

4. Open the notebook:
```bash
jupyter notebook Project_2.ipynb
```

## Project Structure

```
.
├── Project_2.ipynb          # Main Jupyter notebook with analysis
├── Report.pdf                # Project report document
├── README.md                 # This file
├── requirements.txt         # Python dependencies
└── .gitignore               # Git ignore rules
```

## Usage

1. Ensure the dataset file `retail_data_synthetic_50k.xlsx` is in the project directory
2. Open `Project_2.ipynb` in Jupyter Notebook
3. Run all cells sequentially to reproduce the analysis

## Key Findings

- **Quantity** and **Unit_Price** are the strongest predictors of Total_Amount
- **Discount** has a negative correlation with Total_Amount
- Product **Category** and customer demographics show limited impact on Total_Amount in this dataset
- The XGBoost model achieves near-perfect prediction accuracy (R² = 0.9997)

## Technologies Used

- **Python**: Core programming language
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **Matplotlib & Seaborn**: Data visualization
- **Scikit-learn**: Machine learning models and preprocessing
- **XGBoost**: Gradient boosting ensemble model

## Author

[Your Name]
- Course: Practical Data Science
- Institution: Pace University
- Semester: Fall 2025

## License

This project is for educational purposes only.


