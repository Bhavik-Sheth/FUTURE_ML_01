# Sales Forecasting & Analysis

## Overview
This project analyzes sales data from the Superstore dataset to identify trends, seasonality, and forecast future sales using Facebook Prophet. It provides actionable insights into business performance through various visualizations and predictive modeling.

## Key Features
- **Data Cleaning & Preparation**: Processing raw sales data for time series analysis.
- **KPI Analysis**: Calculation of key metrics including Total Revenue, Total Profit, and Average Order Value.
- **Sales Forecasting**: Implementation of the Prophet model to predict future sales trends based on historical data.
- **Comparative Analysis**:
  - **Yearly Sales Growth**: Visualizing performance year-over-year.
  - **Monthly Seasonality**: Identifying high and low sales months.
- **Product Insights**: Ranking top-selling products by revenue.

## Dataset
The analysis uses the "Sample - Superstore" dataset, which includes retail sales data with columns for:
- Order Date
- Sales
- Profit
- Category
- Region
- Product Name
- And more...

## Requirements
To run the notebook, ensure you have the following Python libraries installed:
```bash
pip install pandas numpy matplotlib seaborn prophet kagglehub scikit-learn
```

## Usage
1. Open `ML_02.ipynb` in Jupyter Notebook or VS Code.
2. Run the cells sequentially. The notebook will:
   - Download the dataset automatically using `kagglehub`.
   - Process and clean the data.
   - Display Key Performance Indicators (KPIs).
   - Train the Prophet forecasting model.
   - Generate visualizations for forecasts and sales trends.
