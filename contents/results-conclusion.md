# Results & Conclusion

## Can Machine Learning Beat ESPN?

Our project explored whether machine learning could predict weekly fantasy football points more accurately than ESPN and whether position-specific modeling could improve prediction accuracy.

We evaluated a Global XGBoost model, three position-specific XGBoost models, and ESPN projections using the same 2026 test observations. We also developed a Multiple Linear Regression (MLR) baseline.

## Final Model Performance

Our evaluation included **3,028 player-games from 482 players**, covering Weeks 2–10 of the 2026 NFL season.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| **ESPN** | **4.026** | **5.688** | **0.501** |
| Global XGBoost | 4.385 | 6.033 | 0.439 |
| Clustered XGBoost | 4.640 | 6.250 | 0.397 |

Lower MAE and RMSE indicate better accuracy, while higher R² indicates better explanatory performance.

### Key Finding 1: ESPN Remained the Strongest Benchmark

ESPN achieved the lowest prediction error, with an MAE of 4.026. Our best machine learning approach, Global XGBoost, achieved an MAE of 4.385.

### Key Finding 2: Global XGBoost Outperformed Clustered XGBoost

Our Global XGBoost model outperformed the position-specific models by 0.255 fantasy points in MAE.

This suggests that training one model across multiple player positions was more effective than dividing players into position-based groups for this evaluation.

### Key Finding 3: Retraining Improved Global XGBoost

After combining the training and validation datasets, the retrained Global XGBoost model improved its MAE from **4.582 to 4.385** and its RMSE from **6.197 to 6.033**.

### Additional Baseline: Multiple Linear Regression

Our MLR baseline achieved an MAE of **4.561** in a separate notebook evaluation.

Although this provides a useful reference, it was not verified on the identical matched player-game sample used for the main comparison.

## Challenges and Limitations

- **Unpredictable performances:** Models struggled to capture unusually high or low fantasy scores.
- **Position grouping:** Specialized position models did not consistently improve prediction accuracy.
- **Data limitations:** Evaluation focused on available 2026 games rather than multiple future seasons.
- **Information availability:** Some game-context features require further checks to ensure they are available before kickoff.
- **Lineup decisions:** Prediction error alone does not measure whether the model selects the best starter.

## Future Improvements

1. Improve feature engineering using additional pregame information.
2. Evaluate alternative machine learning algorithms and tuning strategies.
3. Incorporate injury and player availability information.
4. Test model performance across additional NFL seasons.
5. Evaluate start/sit recommendation accuracy directly.

## Final Conclusion

**Machine learning demonstrated potential for fantasy football prediction, but our models did not outperform ESPN overall.**

Among our machine learning approaches, the retrained Global XGBoost model achieved the strongest results. Position-specific modeling did not provide an overall accuracy advantage.

Our project demonstrates how historical football statistics, feature engineering, and machine learning can support data-driven fantasy football decisions while highlighting the importance of rigorous evaluation and reliable benchmarks.

## Project Notebooks

- [Model Evaluation](https://github.com/trma2416/CSCI_5502_Fantasy_Project/blob/main/notebooks/analysis.ipynb)
- [Global XGBoost](https://github.com/trma2416/CSCI_5502_Fantasy_Project/blob/main/notebooks/XGBOOST.ipynb)
- [MLR Baseline](https://github.com/trma2416/CSCI_5502_Fantasy_Project/blob/main/notebooks/MLR_baseline.ipynb)
