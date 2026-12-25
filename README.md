# Feature engineering and preprocessing pipeline

A reusable, leak-free scikit-learn pipeline on the California Housing dataset.

## What it covers
- Train/test split before any fitting
- Median imputation and scaling for numeric columns
- One-hot encoding and target encoding
- Correlation analysis, mutual information and random forest importance

## Results
Random forest test RMSE: 48,384. R²: 0.826.

## Run
    pip install -r requirements.txt
    jupyter notebook feature_pipeline.ipynb

The notebook downloads the data if `housing.csv` is not in the folder.

## Limitations
The data is from 1990, house values are capped, and a random split puts neighbouring areas in both train and test.
