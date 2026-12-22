# Modeling and Evaluation

## Modeling question

**Can a machine learning model predict a player's fantasy points for their next game more accurately than ESPN?** Along the way we also asked whether XGBoost beats linear regression, whether separate models per position beat one model for everyone, and whether changing the inputs or the target helps.

We predict **fantasy points in the player's next game played**, which is not always the next calendar week. Inputs are the player's current-week stats, their season and career averages so far, their last-3-game averages, and the context of the next game (opponent, home or away, roof, surface, temperature, wind, city). ESPN's projection is never a model input. It is only used as the baseline to beat.

## Evaluation design

We kept games in time order instead of splitting them randomly, so the model never trains on future games:

| Split | Games | Rows | Use |
|---|---|---|---|
| Training | 2024 plus 2025 weeks 1–9 | 10,555 | Fit the models |
| Validation | 2025 weeks 10–18 | 3,183 | Pick settings and early stopping |
| Testing | 2026 weeks 1–10 | 3,630 | Final evaluation on unseen games |

### Why we use two metrics

We compare every model with both **MAE** and **RMSE**, because they measure different kinds of mistakes:
- **MAE (mean absolute error)** is the average number of points a prediction misses by. Every point of error counts the same, so it describes a typical week.
- **RMSE (root mean squared error)** squares each miss before averaging, so one 20-point miss counts much more than several small ones. It describes how badly a model misses the big games.

Fantasy scoring is right-skewed, with many low games and a few very high ones, so a model can do well on one metric and poorly on the other. For a fantasy manager both matter: MAE says how close the prediction usually is, and RMSE says whether the model misses the boom weeks that win matchups. We only call a model better when the result holds up on the metric being compared, and we report both so a gain on one is not hiding a loss on the other.

### How we test the difference in error

A lower error on one test set could be luck, so we test the **difference in error** between two predictors scored on the same games (for example, model error − ESPN error):
- **Null hypothesis (H0):** the two predictors have the same error (difference = 0).
- **Alternative (H1):** their errors differ (difference ≠ 0).
- **Paired player bootstrap:** we resample whole players 5,000 times, keeping each player's games together because a player's games are related, and recompute the MAE and RMSE difference each time.
- **Decision:** the 95% confidence interval (α = 0.05) is the middle 95% of those resampled differences. If the interval does not include 0 and p < 0.05, the gap is significant. Otherwise we treat the two predictors as tied.

We use this test for **model selection**: when two models are not significantly different, we keep the simpler one, and a model only counts as better than ESPN if the gap is significant.

## Baseline: multiple linear regression

Text and category columns were one-hot encoded, and 46 repeated (collinear) columns were dropped. We fit one global model and one model per position, where each position only uses the stats that score points for it.

| Model | Test MAE | Test RMSE |
|---|---|---|
| Global MLR | 4.442 | 6.202 |
| Per-position MLR | 4.265 | 6.040 |

<img src="static/assets/img/mlr_actual_vs_predicted_weekly_points_by_position.png" alt="MLR actual vs predicted weekly points by position" style="display: block; width: 85%; margin: 1rem auto;">

## XGBoost

### Parameter search

We tried five settings, each with early stopping on the validation set (stop after 50 rounds without improvement).

| Config | Learning rate | Depth | Trees | Val MAE | Val RMSE |
|---|---|---|---|---|---|
| **high_random** | 0.01 | 5 | 199 | **4.227** | **5.822** |
| deep_regular | 0.005 | 7 | 421 | 4.261 | 5.893 |
| l1_sparse | 0.01 | 4 | 200 | 4.263 | 5.879 |
| baseline | 0.005 | 5 | 385 | 4.284 | 5.901 |
| shallow | 0.01 | 3 | 198 | 4.293 | 5.895 |

`high_random` had the lowest validation error on both metrics, so the rest of the work uses it.

### Global vs per-position XGBoost

| Position | Games | Per-position MAE | Global MAE | Per-position RMSE | Global RMSE |
|---|---|---|---|---|---|
| QB | 364 | 6.327 | 6.122 | 7.773 | 7.685 |
| RB | 859 | 4.143 | 4.221 | 5.922 | 5.983 |
| WR | 1,266 | 4.492 | 4.454 | 6.218 | 6.087 |
| TE | 866 | 3.398 | 3.545 | 4.774 | 4.714 |
| K | 275 | 3.816 | 3.734 | 4.755 | 4.692 |
| All | 3,630 | 4.281 | 4.295 | 5.916 | 5.855 |

The per-position models are slightly better on MAE overall but worse on RMSE, so the metrics disagree. The bootstrap test settles it. The difference is per-position error − global error, and the overall test uses a stricter 98.75% interval:

| Group | Metric | Difference | 98.75% CI | p-value | Significant |
|---|---|---|---|---|---|
| All | MAE | −0.013 | −0.084 to 0.061 | 0.675 | No |
| All | RMSE | 0.060 | −0.033 to 0.158 | 0.114 | No |

Neither overall difference is significant. By position, the only significant result was TE MAE (p = 0.015), and with 10 position tests about one could look significant by chance alone. Since the two approaches are tied, **we kept the simpler global model**: one model and one pipeline instead of five.

### Final model, and changing the inputs and target

The global `high_random` model was retrained on training plus validation data with 200 trees (the count chosen by early stopping). We then tried two changes, each retrained the same way:
- **Points, no averages:** drop the fantasy point averages (season, career and last-3) to see if the model can find patterns on its own.
- **Log points, no averages:** also train on log points, since scoring is skewed. Predictions are turned back into points before scoring.

| Model | Trees | Val MAE | Val RMSE | Test MAE | Test RMSE |
|---|---|---|---|---|---|
| Original (points, with averages) | 200 | 4.227 | 5.822 | 4.250 | 5.796 |
| Points, no averages | 215 | 4.236 | 5.852 | 4.260 | 5.796 |
| Log points, no averages | 279 | 4.020 | 5.915 | 4.043 | 5.901 |

Dropping the averages barely changes anything, because other usage averages (yards, targets, touchdowns) carry the same information. The log target lowers MAE by about 0.2 points but makes RMSE worse. Turning log predictions back into points lands near a player's typical game, which cuts small misses but makes big misses larger. This is exactly the kind of trade-off we report both metrics for.

## Original model vs ESPN

The test set is 2026 weeks 1–10. We dropped 142 of the 3,630 test games because ESPN had no projection, leaving **3,488 games** where both are scored.

| Position | Games | Model MAE | ESPN MAE | Model RMSE | ESPN RMSE |
|---|---|---|---|---|---|
| QB | 363 | 5.980 | 5.270 | 7.551 | 7.067 |
| RB | 830 | 4.277 | 3.920 | 6.033 | 5.699 |
| WR | 1,241 | 4.458 | 4.179 | 6.080 | 5.871 |
| TE | 779 | 3.660 | 3.171 | 4.844 | 4.622 |
| K | 275 | 3.765 | 3.796 | 4.689 | 4.752 |
| **All** | **3,488** | **4.340** | **3.976** | **5.893** | **5.634** |

<img src="static/assets/img/model_vs_espn_mae_rmse_by_position.png" alt="Model vs ESPN MAE and RMSE by position" style="display: block; width: 85%; margin: 1rem auto;">

<img src="static/assets/img/model_vs_espn_mae_rmse_by_week.png" alt="Model vs ESPN MAE and RMSE by week" style="display: block; width: 85%; margin: 1rem auto;">

### Hypothesis test: model vs ESPN

The difference is model error − ESPN error, so a **positive value means ESPN is better**.

| Group | Metric | Difference | 95% CI | p-value | Significant |
|---|---|---|---|---|---|
| All | MAE | 0.365 | 0.272 to 0.460 | <0.001 | Yes |
| All | RMSE | 0.259 | 0.146 to 0.374 | <0.001 | Yes |
| QB | MAE | 0.710 | 0.263 to 1.159 | 0.003 | Yes |
| QB | RMSE | 0.485 | 0.049 to 0.892 | 0.024 | Yes |
| RB | MAE | 0.357 | 0.142 to 0.575 | <0.001 | Yes |
| RB | RMSE | 0.334 | 0.068 to 0.617 | 0.014 | Yes |
| WR | MAE | 0.279 | 0.144 to 0.415 | <0.001 | Yes |
| WR | RMSE | 0.209 | 0.038 to 0.375 | 0.016 | Yes |
| TE | MAE | 0.488 | 0.334 to 0.649 | <0.001 | Yes |
| TE | RMSE | 0.222 | 0.069 to 0.381 | 0.006 | Yes |
| K | MAE | −0.031 | −0.200 to 0.152 | 0.729 | No |
| K | RMSE | −0.063 | −0.203 to 0.096 | 0.403 | No |

ESPN is significantly better overall and at every position except kickers, on both metrics. For kickers the model is slightly ahead, but the difference is not significant.

The plots below show the same test three ways. The confidence interval plot shows each difference with its 95% range: if the range misses 0, the gap is significant. The p-value plot compares each p-value to α = 0.05.

<img src="static/assets/img/hypothesis_test_confidence_intervals_model_vs_espn.png" alt="Confidence intervals, model minus ESPN" style="display: block; width: 85%; margin: 1rem auto;">

<img src="static/assets/img/hypothesis_test_p_values_model_vs_espn.png" alt="p-values, model vs ESPN" style="display: block; width: 70%; margin: 1rem auto;">

**Bootstrap distributions:** Each histogram shows the 5,000 resampled differences for one group and metric. The shaded band is the 95% interval, the black line is the observed difference, and the red dashed line is 0 (no difference). For every position except kickers, the 95% band sits entirely to the right of 0, so the resamples rarely show the model beating ESPN. For kickers the distribution straddles 0, which is why that result is a tie.

<img src="static/assets/img/hypothesis_test_difference_distributions_model_vs_espn.png" alt="Bootstrap distributions of the error difference, model minus ESPN" style="display: block; width: 100%; margin: 1rem auto;">

### Boom and bust

Percent of test games where the actual score beat the prediction by 5 or more points (Boom), landed within 5 points (Near), or fell short by 5 or more (Bust).

| Position | Model Boom | Model Near | Model Bust | ESPN Boom | ESPN Near | ESPN Bust |
|---|---|---|---|---|---|---|
| QB | 27.3 | 52.1 | 20.7 | 23.1 | 54.5 | 22.3 |
| RB | 17.2 | 70.2 | 12.5 | 14.0 | 69.3 | 16.7 |
| WR | 17.8 | 69.5 | 12.7 | 16.1 | 68.3 | 15.6 |
| TE | 11.3 | 76.8 | 11.9 | 11.9 | 78.7 | 9.4 |
| K | 19.3 | 71.6 | 9.1 | 18.2 | 67.6 | 14.2 |

The model plays it safe: its predictions stay close to each player's averages. It misses big games more often than ESPN (higher boom rate at QB, RB, WR and K) but overshoots less often (lower bust rate at QB, RB, WR and K).

<img src="static/assets/img/model_vs_espn_boom_bust_rates_by_position.png" alt="Model vs ESPN boom and bust rates by position" style="display: block; width: 85%; margin: 1rem auto;">

### What drives the model (SHAP)

SHAP measures how much each input pushed each prediction up or down. Who the player is and their recent scoring (season average and last 3 games) are the top three inputs at every position. After those come usage stats such as targets for WRs and TEs, passing yards for QBs, and opponent and stadium for RBs. This shows what the model uses, not what causes scoring.

<img src="static/assets/img/shap_top15_features_global_model.png" alt="Top 15 SHAP features, global model" style="display: block; width: 70%; margin: 1rem auto;">

## Newer models vs ESPN

The same test on the same 3,488 games, for the two newer models. The mean actual score on these games is 7.26.

| Model | MAE | RMSE | Mean prediction | MAE diff vs ESPN (95% CI) | RMSE diff vs ESPN (95% CI) |
|---|---|---|---|---|---|
| Original (points, with averages) | 4.340 | 5.893 | 7.24 | 0.365 (0.272 to 0.460) | 0.259 (0.146 to 0.374) |
| Points, no averages | 4.349 | 5.893 | 7.29 | 0.374 (0.279 to 0.476) | 0.259 (0.146 to 0.376) |
| Log points, no averages | 4.155 | 6.006 | 6.20 | 0.179 (0.079 to 0.280) | 0.372 (0.225 to 0.522) |
| ESPN | 3.976 | 5.634 | 7.34 | | |

All differences in this table are significant (p < 0.001). By position for the log model (positive = ESPN better):

| Group | MAE diff (95% CI) | p-value | RMSE diff (95% CI) | p-value |
|---|---|---|---|---|
| QB | 0.717 (0.232 to 1.191) | 0.004 | 0.540 (0.032 to 1.001) | 0.030 |
| RB | 0.219 (−0.029 to 0.479) | 0.092 | 0.572 (0.197 to 0.955) | 0.002 |
| WR | 0.065 (−0.074 to 0.212) | 0.379 | 0.348 (0.132 to 0.575) | 0.002 |
| TE | 0.120 (0.002 to 0.248) | 0.056 | 0.152 (−0.005 to 0.328) | 0.072 |
| K | 0.032 (−0.207 to 0.280) | 0.802 | 0.083 (−0.127 to 0.306) | 0.449 |

The log model **cuts the MAE gap to ESPN about in half** (0.365 to 0.179), and on MAE it is no longer significantly worse than ESPN for RB, WR or K. TE is borderline: the interval just misses 0 while p = 0.056, because the interval and p-value are worked out slightly differently. But its **RMSE gap grows** (0.259 to 0.372) and it predicts about 1 point low on average. The two metrics point in opposite directions here, which is why we never select a model on MAE alone: the log model is closer in a typical week but misses the big weeks by more.

<img src="static/assets/img/log_model_hypothesis_test_confidence_intervals_vs_espn.png" alt="Confidence intervals, log model minus ESPN" style="display: block; width: 85%; margin: 1rem auto;">

<img src="static/assets/img/log_model_hypothesis_test_p_values_vs_espn.png" alt="p-values, log model vs ESPN" style="display: block; width: 70%; margin: 1rem auto;">

In the log model's bootstrap distributions, the 95% MAE band now includes 0 for RB, WR and K, while the RMSE band stays to the right of 0 everywhere except TE and K.

<img src="static/assets/img/log_model_hypothesis_test_difference_distributions_vs_espn.png" alt="Bootstrap distributions of the error difference, log model minus ESPN" style="display: block; width: 100%; margin: 1rem auto;">

| Position | Original Boom | Original Bust | No averages Boom | No averages Bust | Log model Boom | Log model Bust | ESPN Boom | ESPN Bust |
|---|---|---|---|---|---|---|---|---|
| QB | 27.3 | 20.7 | 26.7 | 27.3 | 31.1 | 15.7 | 23.1 | 22.3 |
| RB | 17.2 | 12.5 | 17.0 | 13.0 | 20.7 | 8.3 | 14.0 | 16.7 |
| WR | 17.8 | 12.7 | 17.7 | 13.9 | 20.8 | 8.0 | 16.1 | 15.6 |
| TE | 11.3 | 11.9 | 11.8 | 12.1 | 14.6 | 7.1 | 11.9 | 9.4 |
| K | 19.3 | 9.1 | 19.3 | 10.9 | 22.2 | 7.3 | 18.2 | 14.2 |

The log model plays it safe even more than the original: its boom rate is the highest of the three models at every position, and its bust rate is the lowest.

<img src="static/assets/img/new_models_vs_espn_boom_bust_rates_by_position.png" alt="Boom and bust rates, all models vs ESPN" style="display: block; width: 100%; margin: 1rem auto;">

**What drives the log model:** Without the fantasy point averages, the top inputs are who the player is and their position, followed by usage averages such as targets, rushing yards and passing yards. These carry the same "this player's normal game" signal as the scoring averages, which is why removing those averages changed little.

<img src="static/assets/img/log_model_shap_top15_features.png" alt="Top 15 SHAP features, log model" style="display: block; width: 70%; margin: 1rem auto;">

**Reproducibility:** See the [Fantasy-Football-Forecasting](https://github.com/trma2416/Fantasy-Football-Forecasting) repository: `notebooks/MLR_baseline.ipynb`, `notebooks/XGBOOST.ipynb` and `notebooks/analysis.ipynb` for the baselines, training, and comparison with ESPN.
