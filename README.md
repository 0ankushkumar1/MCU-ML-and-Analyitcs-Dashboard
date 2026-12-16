# Doom's Empire: MCU Dashboard and Doomsday Box Office Prediction

A Power BI dashboard on all 38 MCU films, plus an ML attempt to predict Avengers: Doomsday's worldwide box office.

## 1. Power BI dashboard

![Dashboard page 1](images/dashboard_page1.png)
![Dashboard page 2](images/dashboard_page2.png)

**Headline numbers:** 38 films · ~$35B worldwide · 7.22 average rating · ~$713M average profit · 3.34x average ROI

**Covers:** top grossing films, box office and profit over time, opening weekends by phase, directors by rating and box office, lead actors by box office, and screen time by actor.

## 2. ML model

**Goal:** predict a film's worldwide box office using only information known before release.

**Approach**
- 38 films, 17 pre-release features (budget, release timing, series history, returning cast, recent MCU performance)
- Post-release data (opening weekend, ratings) excluded to avoid leakage
- Target: log of worldwide box office
- Walk-forward validation (train on earlier films, predict the next one), then a final test on the last 8 films
- 20 models tested: Lasso, Ridge, ElasticNet, PCA + regression, KNN, SVR, Random Forest, Extra Trees, Gradient Boosting, XGBoost, LightGBM, ARIMA, LSTM, ensembles and baselines

**Results**

| Check | Best | MAE |
|---|---|---|
| Walk-forward (15 films) | Lasso | $358M (33% better than median guess) |
| Unseen test (8 films) | Median guess | $541M |

**Takeaways**
- Simple Lasso beat XGBoost, LightGBM and LSTM.
- On unseen films, no model clearly beat a median guess.
- The biggest misses came from things outside the data: Black Widow (COVID, same-day Disney+ release) and No Way Home (nostalgia).
- With only 38 films, this model can't give a reliable Doomsday prediction. Next step: a top-down guesstimate.

## Run it

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost lightgbm statsmodels tensorflow
jupyter notebook DoomsdayPrediction.ipynb
```

Open `MCU_Dashboard.pbix` in Power BI Desktop.

**Tools:** Power BI · Python · scikit-learn · XGBoost · LightGBM · statsmodels · TensorFlow
