# Results & Conclusion

## Can We Beat ESPN?

We tested whether machine learning could predict weekly fantasy points more accurately than ESPN's projections. We built linear regression baselines and XGBoost models, compared one global model with per-position models, and tried removing the fantasy point averages and training on log points.

## Final Model Performance

All predictors below are scored on the same **3,488 games** from 2026 weeks 1–10 (games with an ESPN projection). The difference columns are model error − ESPN error with 95% bootstrap confidence intervals, so positive means ESPN is better.

| Model | MAE | RMSE | MAE diff vs ESPN | RMSE diff vs ESPN |
|---|---:|---:|---|---|
| **ESPN** | **3.976** | **5.634** | | |
| XGBoost, log points, no averages | 4.155 | 6.006 | 0.179 (0.079 to 0.280) | 0.372 (0.225 to 0.522) |
| XGBoost, original (points, with averages) | 4.340 | 5.893 | 0.365 (0.272 to 0.460) | 0.259 (0.146 to 0.374) |
| XGBoost, points, no averages | 4.349 | 5.893 | 0.374 (0.279 to 0.476) | 0.259 (0.146 to 0.376) |

Lower MAE and RMSE are better. MAE shows how far off a prediction usually is, and RMSE shows how badly a model misses the big games.

### Key Finding 1: ESPN Was the Most Accurate

ESPN had the lowest MAE and RMSE, and every gap in the table above is significant (p < 0.001). The original model trails ESPN significantly on both metrics at every position except kickers, where the two are tied.

### Key Finding 2: XGBoost Beat Linear Regression

XGBoost beat linear regression at every step. The best XGBoost model had a test MAE of 4.04 on all 3,630 test games, against 4.25 for the best linear regression (per-position).

### Key Finding 3: One Global Model Was Enough

Per-position XGBoost models were slightly better on MAE but worse on RMSE, and the bootstrap test found neither difference significant. Since they were tied, we kept the simpler global model.

### Key Finding 4: The Log Target Trades One Metric for the Other

Training on log points halved the MAE gap to ESPN (0.37 to 0.18), but the RMSE gap grew (0.26 to 0.37) and its predictions run about 1 point low on average. It is closer in a typical week but misses big weeks by more, which is why we judge models on both metrics. Removing the fantasy point averages on its own changed almost nothing, because other usage averages carry the same information.

## Challenges and Limitations

- **Playing it safe:** The models keep predictions close to each player's usual score and miss boom games more often than ESPN. Part of this may come from filling missing scores with the player's average.
- **Missed games are not counted:** The target is a player's next appearance, so injured or inactive weeks are left out, and the model has no bench/starter information.
- **One test window:** Results come from 2026 weeks 1–10 only.
- **Lineup decisions:** ESPN has lower error on average, but picking a lineup is still each manager's decision when given two predictions. Prediction error alone does not show whether a model picks the best starters.

## Future Improvements

1. Fix the log model's low predictions when converting back to points (for example, with a correction factor estimated on the validation set), then recheck RMSE and the boom rate.
2. Try an XGBoost objective built for skewed scores, such as Poisson or Tweedie, that does not pull predictions down.
3. Look at QBs separately, the one position where ESPN is still significantly better on MAE for the log model.
4. Fill missing scores and projections with a model instead of averages.
5. Predict when a player is likely to boom or bust, since those games decide matchups.

## Final Conclusion

**We did not beat ESPN.** ESPN's projections are significantly more accurate overall on both MAE and RMSE. Our best model on MAE (the log model) cut the gap in half, but at the cost of larger misses on big games. The models mostly rely on who the player is and their recent scoring, so they give a reasonable second opinion but not a replacement for ESPN.

## Project Notebooks

- [Data Cleaning](https://github.com/trma2416/Fantasy-Football-Forecasting/blob/main/notebooks/data_cleaning.ipynb)
- [EDA](https://github.com/trma2416/Fantasy-Football-Forecasting/blob/main/notebooks/EDA.ipynb)
- [MLR Baseline](https://github.com/trma2416/Fantasy-Football-Forecasting/blob/main/notebooks/MLR_baseline.ipynb)
- [XGBoost](https://github.com/trma2416/Fantasy-Football-Forecasting/blob/main/notebooks/XGBOOST.ipynb)
- [Model vs ESPN Analysis](https://github.com/trma2416/Fantasy-Football-Forecasting/blob/main/notebooks/analysis.ipynb)
