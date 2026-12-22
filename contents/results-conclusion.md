# Results & Conclusion

## Can Machine Learning Beat ESPN?

We tested whether machine learning could predict weekly fantasy points more accurately than ESPN, and whether separate models for groups of positions would help.

We compared a Global XGBoost model, three position-grouped XGBoost models, and ESPN's projections on the same 2026 test games. We also built a Multiple Linear Regression (MLR) baseline.

## Final Model Performance

The evaluation covers **3,028 player-games from 482 players** in Weeks 2–10 of the 2026 NFL season.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| **ESPN** | **4.026** | **5.688** | **0.501** |
| Global XGBoost | 4.385 | 6.033 | 0.439 |
| Clustered XGBoost | 4.640 | 6.250 | 0.397 |

Lower MAE and RMSE mean more accurate predictions, and a higher R² means more of the variation in scores is explained.

### Key Finding 1: ESPN Was the Most Accurate

ESPN had the lowest error (MAE 4.026). Our best model, Global XGBoost, had an MAE of 4.385, about 0.36 points worse per game.

### Key Finding 2: One Global Model Beat the Position Groups

Global XGBoost beat the position-grouped models by 0.255 points in MAE. Training one model on all positions worked better than splitting players into groups.

### Key Finding 3: Retraining Improved Global XGBoost

Retraining on the combined training and validation data improved the global model's MAE from **4.582 to 4.385** and its RMSE from **6.197 to 6.033**.

### Additional Baseline: Multiple Linear Regression

The MLR baseline had an MAE of **4.561**, worse than Global XGBoost. It was scored on a slightly different set of test games (including games without an ESPN projection), so it is not a direct comparison.

## Challenges and Limitations

- **Unpredictable games:** The models struggled with unusually high or low scores.
- **Position grouping:** The grouped models were less accurate than the global model at every position except kicker.
- **One test window:** We only tested on part of the 2026 season.
- **Pregame information:** Some game-context features need to be checked to make sure they are known before kickoff.
- **Lineup decisions:** Prediction error alone does not show whether the model picks the best starters.

## Future Improvements

1. Add more pregame information to the features.
2. Try other models and tuning settings.
3. Include injury and player availability information.
4. Test on more NFL seasons.
5. Measure start/sit accuracy directly.

## Final Conclusion

**Machine learning shows promise for fantasy football predictions, but our models did not beat ESPN.**

Of our models, the retrained Global XGBoost was the most accurate, and splitting players by position did not help. Most of its accuracy comes from each player's own past scoring.

## Project Notebooks

- [Model Evaluation](https://github.com/trma2416/CSCI_5502_Fantasy_Project/blob/main/notebooks/analysis.ipynb)
- [Global XGBoost](https://github.com/trma2416/CSCI_5502_Fantasy_Project/blob/main/notebooks/XGBOOST.ipynb)
- [MLR Baseline](https://github.com/trma2416/CSCI_5502_Fantasy_Project/blob/main/notebooks/MLR_baseline.ipynb)
