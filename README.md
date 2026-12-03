# Wholesale_Customers_Clustering_and_Fitting

## Project Overview

This project analyses wholesale customer purchasing behaviour using K-means clustering and linear regression. The objective is to identify customer segments based on annual expenditure and predict detergent and paper expenditure using grocery spending.

## Dataset

The Wholesale Customers dataset contains 440 customer records and eight variables, including six expenditure categories and two categorical identifiers.

Dataset source:
https://archive.ics.uci.edu/dataset/292/wholesale+customers

## Methodology

- Data cleaning and validation
- Descriptive statistical analysis
- Correlation analysis
- Logarithmic transformation and feature standardisation
- K-means clustering
- Elbow method and silhouette analysis
- Back-scaled cluster visualisation
- Unseen customer cluster predictions
- Linear regression
- Five-fold cross-validation
- Confidence intervals and prediction intervals
- Residual analysis

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Statsmodels

## How to Run

1. Download the Python notebook.
2. Open the notebook in Google Colab.
3. Run all code cells.
4. Upload the Wholesale customers data.csv file when requested.
5. View the statistical results and visualisations.
6. Download the generated output ZIP file.

## Key Results

- Total observations: 440
- Missing values: 0
- Duplicate records: 0
- Selected number of clusters: 2
- Training silhouette score: 0.2933
- Testing silhouette score: 0.2843
- Pearson correlation: 0.9246
- Training R²: 0.8665
- Testing R²: 0.7391
- Testing MAE: 1109.91
- Testing RMSE: 1682.87
- Prediction interval coverage: 95.45%

## Generated Visualisations

1. Distribution of grocery expenditure
2. Mean spending by category
3. Correlation heatmap
4. Elbow and silhouette analysis
5. Back-scaled customer clusters
6. Unseen customer predictions
7. Linear fitting with prediction uncertainty
8. Regression residual diagnostics

## Limitations

The clustering results show relatively weak separation and sensitivity to data transformation. The regression model produces some negative predictions and demonstrates heteroskedasticity, limiting its reliability for individual expenditure forecasting.

## Conclusion

The analysis identifies two commercially interpretable customer segments and a strong positive relationship between grocery and detergent expenditure. The findings support exploratory customer segmentation and aggregate inventory planning, although further validation is required before operational implementation.

## Author

Student Name: [Your Name]

Student ID: [Your Student ID]

## Assignment

Clustering and Fitting – Report (20%)

University of Hertfordshire
