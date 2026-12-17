# Machine Learning Based Rainfall Prediction

## Project Overview
This project analyzes historical rainfall data across Indian meteorological subdivisions and estimates annual rainfall using machine learning regression algorithms.

The project explores rainfall patterns, performs data preprocessing and visualization, and compares Linear Regression and Random Forest Regression models.

## Dataset
- Historical Indian rainfall data (1901–2015).
- 36 meteorological subdivisions.
- 4,116 original records.
- 19 columns containing monthly, seasonal and annual rainfall information.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature selection and encoding
5. Training and testing data split (70:30)
6. Linear Regression model training
7. Random Forest Regression model training
8. Model evaluation and comparison
9. Visualization and model saving

## Machine Learning Algorithms
- Linear Regression
- Random Forest Regression

## Model Performance

| Metric | Linear Regression | Random Forest |
|---|---:|---:|
| MAE | 20.01 | 101.82 |
| RMSE | 35.40 | 158.31 |
| R² Score | 0.99846 | 0.96927 |

Linear Regression performed better than Random Forest on the test dataset.

## Visualizations
The project includes:
- Average annual rainfall trend
- Average monthly rainfall
- Top 10 subdivisions by average annual rainfall
- Actual vs predicted rainfall
- Residual plot
- Model performance comparison

## Project Structure

```text
Rainfall-Prediction/
│
├── dataset/
│   └── rainfall.csv
│
├── notebooks/
│   └── Rainfall_Prediction.ipynb
│
├── models/
│   └── rainfall_prediction_model.pkl
│
├── visualizations/
│   ├── annual_rainfall_trend.png
│   ├── monthly_rainfall.png
│   ├── actual_vs_predicted.png
│   ├── residual_plot.png
│   └── model_comparison.png
│
└── README.md
```

## Important Note
This project estimates annual rainfall using monthly rainfall measurements from the same year. It is a historical-data regression exercise, not a future-year weather forecasting system.

## Conclusion
The project demonstrates data preprocessing, exploratory data analysis, regression modelling, performance evaluation and visualization using Python and Scikit-learn. Linear Regression achieved better test-set performance than Random Forest in this experiment.