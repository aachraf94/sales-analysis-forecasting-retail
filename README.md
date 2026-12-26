# Retail Sales Analysis and Forecasting

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EC6B23)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A comprehensive data science project focused on analyzing retail sales data, identifying business insights, and building predictive models to forecast future sales performance.

## 📋 Project Overview

This project involves end-to-end data science workflow including data exploration, cleaning, analysis, visualization, and predictive modeling for a retail company. The goal is to understand business performance, identify key trends, and provide actionable recommendations to improve sales.

## 🎯 Objectives

1. **Data Exploration and Cleaning**: Handle missing values, identify data quality issues, and prepare the dataset for analysis
2. **Business Analysis**: Answer key business questions about sales performance
3. **Visualization**: Create meaningful visualizations to showcase trends and insights
4. **Predictive Modeling**: Build and evaluate models to predict daily store revenue
5. **Recommendations**: Provide data-driven strategies to increase revenue
6. **Presentation**: Summarize findings and discuss data science trends and challenges

## 📊 Dataset

**Source**: [Retail Sales Dataset on Kaggle](https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset/data)

The dataset contains retail sales transaction data including information about products, categories, regions, stores, and revenue.

## 📁 Project Structure

```
sales-analysis-forecasting-retail/
│
├── data/                  # Not versioned: download it from Kaggle
│   ├── raw/               # Original dataset from Kaggle
│   ├── processed/         # Cleaned and transformed data
│   └── external/          # Any additional datasets
│
├── notebooks/
│   └── 01_retail_analysis.ipynb  # Main analysis notebook
│
├── models/                # Saved models (created by the notebook)
├── reports/               # Generated reports and figures
│
├── requirements.txt       # Python dependencies
├── README.md              # Project documentation
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Installation

1. Clone the repository:

```bash
git clone https://github.com/aachraf94/sales-analysis-forecasting-retail.git
cd sales-analysis-forecasting-retail
```

2. Install required packages:

```bash
pip install -r requirements.txt
```

3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset/data) and place it in the `data/raw/` directory.

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open and run `notebooks/01_retail_analysis.ipynb`

## 🔍 Results

The dataset holds 1,000 transactions from 2023.

**Sales analysis**

- **Electronics** is the first category: $156,905 of revenue, 34.4% of the total
- **Beauty** has the highest average transaction ($467.48) but the lowest quantity sold (771 units)
- **May 2023** is the best month ($53,150)
- Customers are evenly split (510 women, 490 men) and are about 41 years old on average

**Daily revenue model** (chronological split, last 20% of the days as test set)

| Model | Test RMSE | Test MAE | Test R² |
|---|---|---|---|
| XGBoost | $215.72 | $138.49 | 0.951 |
| Random Forest | $242.63 | $154.49 | 0.938 |

A linear regression reaches R² = 1.0. This perfect score is a warning, not a success: some features are computed from the sales
of the same day, so they already contain the answer. These models therefore explain the revenue of a day; forecasting future
days requires keeping only the features known in advance (calendar, lags, moving averages).

**Recommendations**: cross-sell beauty products at checkout, create Electronics + Clothing bundles, and segment offers by age.

## 🛠️ Technologies Used

- **Python**: Primary programming language
- **Pandas & NumPy**: Data manipulation and analysis
- **Matplotlib, Seaborn, Plotly**: Data visualization
- **Scikit-learn**: Machine learning models and evaluation
- **XGBoost**: Advanced gradient boosting
- **Jupyter Notebook**: Interactive development environment

## 📜 License

Code under the [MIT](LICENSE) license, by [Achraf Abdelkebir](https://github.com/aachraf94). The dataset keeps the terms of its Kaggle page.
