# Processed Datasets – Munich Heat Event Forecasting

## 1. Overview

The processed datasets provide a common data foundation for next-day maximum temperature and hot day forecasting in Munich.

The data preparation workflow is documented in `notebooks/data_preparation.ipynb`.

| Property | Munich-only | Regional |
|---|---:|---:|
| Weather stations | 1 | 6 |
| Observations | 14,961 | 14,961 |
| Predictor features | 88 | 396 |
| Target variables | 2 | 2 |
| Total columns | 92 | 400 |

- Data source: German Weather Service (DWD)
- Temporal resolution: Daily
- Target period: 1985-01-15 to 2025-12-31
- Forecast horizon: One day ahead

## 2. Dataset Scenarios

**Munich-only:** Meteorological observations and engineered features from the Munich weather station.

**Regional:** Additional meteorological observations and engineered features from Augsburg, Altomünster, Holzkirchen, Ebersberg and Attenkam.

Both scenarios include identical calendar features, target variables and temporal splits.

## 3. Available Files

Each scenario directory contains four CSV files:

- `*_full.csv`: Complete dataset
- `*_train.csv`: Training set
- `*_validation.csv`: Validation set
- `*_test.csv`: Test set

The predefined splits should be used consistently across all forecasting models.

## 4. Temporal Splits

| Split | Target period | Observations | Hot days |
|---|---|---:|---:|
| Training | 1985–2014 | 10,943 | 275 |
| Validation | 2015–2019 | 1,826 | 98 |
| Test | 2020–2025 | 2,192 | 105 |

The validation set is intended for model selection and hyperparameter tuning. The test set is reserved for final model evaluation.

## 5. Predictor Features

The datasets include:

- Original meteorological observations
- Calendar features, including cyclical encoding
- Lagged features: 1, 2, 3 and 7 days
- Rolling statistics: 3, 7 and 14 days

Meteorological features are prefixed with the corresponding weather station name.

All meteorological predictors use observations from day t or earlier.

## 6. Target Variables and Metadata

| Column | Description |
|---|---|
| `target_temperature_max` | Maximum air temperature in Munich on day t+1 (°C) |
| `target_hot_day` | Binary indicator of a hot day on day t+1 (temperature ≥ 30°C) |
| `date` | Forecast origin (day t) |
| `target_date` | Forecast target date (day t+1) |

Both target variables and both date columns must be excluded from the direct predictor matrix.

## 7. Missing Values and Preprocessing

Missing predictor values are retained in the exported datasets. No target values are missing.

No imputation, scaling, normalization, resampling or model-specific feature selection has been performed.

Any data-dependent preprocessing must be fitted on the training data during model selection.

## 8. Important Modeling Guidelines

- Use the predefined chronological splits.
- Do not randomly shuffle and repartition the time series.
- Avoid using future observations as predictors.
- Fit seasonal climatology baselines using training data only during model selection.
- Use consistent evaluation metrics across dataset scenarios.
- Consider class imbalance when evaluating hot day classification.
- Do not use the test set for model optimization.

The forecasting setup assumes that complete daily meteorological observations are available at the forecast origin. Actual real-time DWD data availability has not been verified.

## 9. Data Quality

All eight exported datasets passed the final quality checks, including dataset dimensions, column consistency, temporal alignment, missing value locations and numerical consistency.

The datasets are ready for model-specific preprocessing, training and evaluation.

## 10. Example Usage

The following example assumes that the notebook
is executed from the notebooks directory.

```python
import pandas as pd
from pathlib import Path

data_dir = Path("../data/processed/munich_only")

train = pd.read_csv(data_dir / "munich_only_train.csv")
val = pd.read_csv(data_dir / "munich_only_validation.csv")
test = pd.read_csv(data_dir / "munich_only_test.csv")

exclude_columns = [
    "date",
    "target_date",
    "target_temperature_max",
    "target_hot_day"
]

# Prepare predictors
X_train = train.drop(columns=exclude_columns)
X_val = val.drop(columns=exclude_columns)
X_test = test.drop(columns=exclude_columns)

# Regression targets
y_train = train["target_temperature_max"]
y_val = val["target_temperature_max"]
y_test = test["target_temperature_max"]
```

For hot day classification, use `target_hot_day`
instead of `target_temperature_max`.

For the regional scenario, use the corresponding
files in the regional directory.