# Weather-Forecasting-Python

This project evaluates standard Machine Learning algorithms to forecast temperatures in Bern (12, 24, and 48-hour horizons), using approximately 90 cross-sectional covariates collected from 10 weather stations across Switzerland. 

On one hand, the code allows for the exploration of predictive models with varying degrees of complexity (OLS and Ridge, but also Random Forests and Gradient Boosting) while understanding their characteristics and flaws. On the other hand, it helps in understanding how to articulate data-leakage safe preprocessing and modeling pipelines within a complex project.

The training and test datasets were provided as part of a data competition for the course "S403011 - Machine Learning" at the University of Geneva.

## Methodology

The analysis follows a multi-step workflow:

- **Exploratory data analysis:** examination of missing values, variable distributions, outliers, correlations, and redundancy across weather stations.
- **Preprocessing:** treatment of missing observations, categorical encoding of seasonal information, cyclical representation of the hour variable, and scaling where required.
- **Feature engineering:** construction of station-level aggregates and temperature variation indicators using available lagged measurements.
- **Model estimation:** comparison of Ordinary Least Squares (OLS), Ridge Regression, Random Forest, and Gradient Boosting.

Preprocessing and model estimation were organized around training and validation subsets to limit data leakage. Model performance was assessed separately for each forecasting horizon.

## Model evaluation

Cross-validation Mean Absolute Error (MAE) was used as the primary criterion for model comparison and selection. The hold-out test set was reserved for final performance assessment and residual diagnostics.

The following table reports the hold-out MAE for each model:

| Model | +12h | +24h | +48h |
|---|---:|---:|---:|
| OLS | 3.38 | 2.07 | 2.60 |
| Ridge | 1.96 | 2.00 | 2.55 |
| Random Forest | 1.84 | 1.87 | 2.40 |
| Gradient Boosting | **1.63** | **1.90** | 2.41 |

*MAE is expressed in °C.*

Gradient Boosting was selected as the preferred model. Its early-stopping procedure helps control model complexity and produces a more limited train–test performance gap than Random Forest. Although Random Forest remains competitive, particularly at longer horizons, its training performance indicates a greater tendency to overfit.

## Main findings

The results highlight the advantages of non-linear ensemble methods for this forecasting task. Both Random Forest and Gradient Boosting generally outperform the linear specifications, suggesting that meteorological relationships involve non-linearities and interactions that are not fully captured by linear models.

Prediction accuracy decreases with the forecasting horizon, with the highest error observed at +48 hours. Residual diagnostics for Gradient Boosting show limited global bias, while dispersion increases at longer horizons.

For the competition's +24-hour prediction target, Gradient Boosting was retained as the preferred specification.

## Limitations

The dataset does not contain complete timestamp information, preventing the reconstruction of chronological order. Consequently, random train–test splitting and cross-validation were used instead of time-ordered validation. This limits the extent to which the evaluation reproduces a strictly prospective forecasting setting.

Furthermore, early stopping introduces an additional model-selection step. A fully nested validation procedure would provide a more rigorous assessment of the resulting generalization performance.

Overall, the project illustrates the practical challenges of applying and evaluating predictive models on structured meteorological data, particularly regarding preprocessing, feature engineering, model complexity, and validation.

