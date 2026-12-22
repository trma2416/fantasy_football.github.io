# Milestone 3: Modeling and Evaluation

## Modeling question

**Can a machine learning model predict a player's next fantasy score more accurately than ESPN, and do separate models for groups of positions beat one model for everyone?** Our broader goal is to help fantasy managers make better weekly start/sit decisions.

We predict **fantasy points in the player's next game played**, which is not always the next calendar week. Each row uses stats from the player's previous games plus information about the upcoming game.

## Methods and rationale

We compared three approaches:

| Approach | Model and inputs | Why compare it? |
|---|---|---|
| **ESPN** | ESPN's published fantasy point projections | The benchmark fantasy managers already use |
| **Global XGBoost** | One model for all positions (QB, RB, WR, TE, K); **97 features** | Tests whether one shared model works best |
| **Position-grouped XGBoost** | Three models: **RB**, **QB + TE** and **WR + K**, each using the same 97 features but trained only on its own positions | Tests whether focusing on similar positions helps |

We chose the position groups by fitting a linear regression (MLR) for each position and grouping positions whose game-context coefficients looked alike. These groups are only a rough guide: the regressions explained very little (R² ≤ 0.04), and the WR + K pairing does not make much football sense.

We used XGBoost because it handles a mix of numeric and categorical features, missing values, and nonlinear relationships. The features include season-to-date, career, and last-three-game averages, recent box score stats, and next-game context such as opponent, location, and weather.

## Evaluation design

We kept games in time order instead of splitting them randomly:

| Partition | Seasons / weeks | Use |
|---|---|---|
| Training | 2024 and 2025 weeks 1–9 | Fit the models |
| Validation | 2025 weeks 10–18 | Tune settings and early stopping |
| Testing | 2026, predicting weeks 2–10 | Evaluate the final models on new games |

After choosing settings, the global model was retrained on the training and validation data combined. In `analysis.ipynb`, we matched predictions on **player ID and predicted week**, kept only games with an ESPN projection, and checked that both pipelines had the same actual scores. The final comparison has **3,028 player-games from 482 players** (WR 1,069; RB 720; TE 701; QB 304; K 234), and all three approaches were scored on the **same games**.

We report **MAE** (average miss in fantasy points; our main metric), **RMSE** (punishes big misses more), and **R²** (how much of the variation in scores is explained). Lower MAE and RMSE and higher R² are better.

## Key results

| Predictor | Player-games | MAE ↓ | RMSE ↓ | R² ↑ |
|---|---:|---:|---:|---:|
| **ESPN projections** | 3,028 | **4.026** | **5.688** | **0.501** |
| Global XGBoost | 3,028 | 4.385 | 6.033 | 0.439 |
| Combined position-grouped XGBoost | 3,028 | 4.640 | 6.250 | 0.397 |

<img src="static/assets/img/milestone3_model_comparison.png" alt="MAE comparison of ESPN, Global XGBoost, and Clustered XGBoost" style="display: block; width: 85%; margin: 1rem auto;">

*Figure: Mean absolute error on the same 3,028 matched 2026 player-games. Lower is better.*

**ESPN is the most accurate predictor.** Its MAE is 0.359 points lower than Global XGBoost. Of our models, **Global XGBoost is better**: its MAE is 0.255 points lower than the grouped models, about **5.5% lower**. A bootstrap test over players shows both gaps are reliable (neither 95% confidence interval includes zero).

ESPN also wins head-to-head: Global XGBoost was closer than ESPN on **1,269 of 3,028 games (41.9%)**, and the grouped models on **1,207 (39.9%)**. ESPN had the lowest MAE in every test week and at every position except kicker, and the global model beat the grouped models in every week.

## Interpretation and examples

The global model mostly relies on **who the player is** and their past fantasy point averages. Opponent and game location are the only game-context features in its top 15. This explains what the model uses, **not what causes scoring**.

The models tend to predict close to a player's usual score and miss very high or very low games. For example, Jahmyr Gibbs scored **41.4**, **37.7** and **44.2** points in weeks 3, 5 and 10, while both models predicted only about 17–22 points every week. Single examples like this show the pattern but do not decide which model is better.

**Model choice:** We prefer **Global XGBoost** over the grouped models because it is more accurate and only needs one model and one pipeline. However, **neither of our models beats ESPN**, so we would not recommend replacing ESPN's projections with them for real start/sit decisions.

## Limitations and next steps

- **One test window:** Results come from 2026 weeks 2–10 with one random seed and one set of settings. The bootstrap covers variation across players, not from retraining.
- **Pregame information:** Some features, such as recorded game-day weather, may not be known before kickoff. These should be checked or replaced (for example, with forecasts) before using the model for real decisions.
- **Missed games are not counted:** The target is the player's next appearance, so injured or inactive weeks (where a manager would get 0 points) are left out.
- **Only ESPN-projected players:** Players without an ESPN projection are not in the test set.
- **Ranking not measured:** Start/sit is about ranking players within a position each week. Future work should measure ranking accuracy, not just point error.

**Reproducibility:** See `analysis.ipynb`, `notebooks/XGBOOST.ipynb`, `notebooks/XGBoost_cluster.ipynb`, and `notebooks/Modeling_data_prep.ipynb` for the evaluation, training, and position-grouping steps.
