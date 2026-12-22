## Data Provenance and Acquisition   
**Source:**   
API URLs:  
1. Historical game data (per-game stat lines): [Game Logs](https://site.web.api.espn.com/apis/common/v3/sports/football/nfl/athletes/{pid}/gamelog)  
2. Weekly fantasy data (actual and ESPN projected fantasy points): [Fantasy Player Data](https://lm-api-reads.fantasy.espn.com/apis/v3/games/ffl/seasons/{season}/segments/0/leaguedefaults/3?view=kona_player_info)  
3. Next game schedule (opponent and home/away for the upcoming week): [Scoreboard](https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard)  
4. Game conditions (stadium, roof, surface, weather): nflverse schedules, loaded with the `nflreadpy` Python package (`nfl.load_schedules(seasons=[2024, 2025, 2026])`)  
   
**Date accessed:** December 2026. Results will change over time as new 2026 games are added.  
**License/term:** No formal license. The ESPN endpoints (Sources #1–#3) are public but undocumented, and ESPN's Terms of Use apply. The nflverse schedule data (Source #4) is openly published by the nflverse project.  
**Geographic and time coverage:** No geographic criteria. Covers the 2024 and 2025 regular seasons (weeks 1–18) and the 2026 season through week 10.  
**Approximate size:** The cleaned dataset (`data/df_final.csv`) has 20,854 rows covering 959 players (QB, RB, WR, TE, K).  
**Unit of observation:** One row is one player's game (a player-game).  
**Why each source fits the research question, and what it is missing:**  
- Historical game data: Shows how each player has performed in past games, which is the main input for predicting their next score. It does not say who the player faces next.  
- Weekly fantasy data: Gives the actual fantasy points each player scored each week (what we want to predict) and ESPN's projection for that week (the baseline we compare against). It does not include game stats, so we join it with Source #1.  
- Next game schedule: Tells us who each player plays next and whether it is a home or away game. It contains nothing beyond the schedule.  
- Game conditions: Weather, roof type and playing surface can affect performance (for example, wind lowers passing and kicking output). It has no player-level data, and temperature and wind are not recorded for dome games.  
**Describe the acquisition method:** API (Sources #1–#3 through `requests` in `src/Extract_stats.py` and `src/Extract_fantasy_points.py`, with at most 8 requests at a time; Source #4 through the `nflreadpy` package). The whole dataset can be rebuilt with `src/data_pipeline.py`.

## Data Cleaning
- Weekly fantasy points are matched to each game by player, season and week (a player plays at most one game per week).
- Domes are set to 70 degrees with no wind, missing outdoor weather uses that city's average, and missing surfaces use the stadium's usual surface.
- Missing fantasy points are filled with the player's season average so far, and missing ESPN projections with that week's actual points. Because of that second fill, the model comparison only uses games with a real ESPN projection.
- Each team's passing and rushing defense is ranked using only earlier weeks, so no future information leaks into the features.

## Exploratory Data Analysis
A summary of `notebooks/EDA.ipynb`, which uses `data/df_final.csv` (all three seasons).

**Fantasy points (target):** Scoring is right-skewed (skewness 1.47): many games score close to zero and a few score very high. Over a quarter of player-games (27.4%) score exactly 0.

<img src="static/assets/img/eda_fantasy_score_categories_2025.png" alt="Fantasy score categories" style="display: block; width: 80%; margin: 1rem auto;">

**By position:** Zero scores are most common for TEs (42.7%) and WRs (30.1%), and only 2.8% of kicker games are zeros.

<img src="static/assets/img/eda_fantasy_points_distribution_by_position_2025.png" alt="Fantasy points by position" style="display: block; width: 80%; margin: 1rem auto;">

| Position | Games | Mean | Median | Std. dev. | Min | Max |
| --- | --- | --- | --- | --- | --- | --- |
| QB | 1,902 | 12.90 | 12.84 | 9.45 | −4.44 | 51.88 |
| RB | 4,978 | 6.63 | 3.50 | 8.01 | −2.30 | 55.40 |
| WR | 7,647 | 6.21 | 3.50 | 7.46 | −3.00 | 55.40 |
| TE | 4,854 | 3.93 | 1.59 | 5.65 | −0.60 | 45.60 |
| K | 1,473 | 8.26 | 8.00 | 4.76 | −2.00 | 26.00 |

Scoring differs a lot by position, so position should be a model feature, or models should be built or evaluated per position.

**Weekly trend:**

<img src="static/assets/img/eda_weekly_avg_median_fantasy_points_2025.png" alt="Weekly average and median fantasy points" style="display: block; width: 80%; margin: 1rem auto;">

The weekly mean and median move around from week to week but show no clear upward or downward trend. The median stays below the mean every week, another sign of the right skew.

**ESPN projections as a baseline:**

<img src="static/assets/img/eda_espn_projected_vs_actual_points_2025.png" alt="ESPN projected vs actual points" style="display: block; width: 80%; margin: 1rem auto;">

Across all 20,854 games, ESPN's projections have a correlation of 0.717 with actual points, an MAE of 3.61 and an RMSE of 5.34. The mean signed error is −0.05, so ESPN is not consistently too high or too low. These numbers include games where a missing projection was filled with the actual score, which makes ESPN look somewhat better than it is.

| Position | ESPN MAE | ESPN RMSE |
| --- | --- | --- |
| QB | 5.28 | 7.16 |
| WR | 3.82 | 5.55 |
| K | 3.73 | 4.74 |
| RB | 3.57 | 5.38 |
| TE | 2.61 | 4.17 |

<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap; margin: 1rem 0;">
  <div style="flex: 1 1 300px;">
    <img src="static/assets/img/eda_espn_projection_error_distribution_by_position_2025.png" alt="ESPN projection error by position" style="width: 100%;">
  </div>
  <div style="flex: 1 1 300px; display: flex; flex-direction: column; gap: 16px;">
    <img src="static/assets/img/eda_espn_mae_rmse_by_position_2025.png" alt="ESPN MAE and RMSE by position" style="width: 100%;">
    <img src="static/assets/img/eda_espn_projection_error_distribution_2025.png" alt="ESPN projection error distribution" style="width: 100%;">
  </div>
</div>

**Boom and bust:** A boom is a game that beats the projection by 5 or more points, and a bust is one that falls short by 5 or more. QBs have the most of both (21.5% boom, 21.2% bust), but they also score the most points, so a fixed 5-point cutoff makes their rates look higher. TEs stay closest to their projection (82.9% of games).

<img src="static/assets/img/eda_espn_boom_bust_rates_by_position_2025.png" alt="ESPN boom and bust rates by position" style="display: block; width: 80%; margin: 1rem auto;">

**Home vs. away:** Players score slightly more at home at every position, but the gap is small (0.1 to 0.3 points).

<img src="static/assets/img/eda_home_vs_away_points_by_position_2025.png" alt="Home vs away points by position" style="display: block; width: 80%; margin: 1rem auto;">

**Modeling implications:**
- Use ESPN's projections as the baseline to beat, with time-ordered splits (train on earlier games, test on later ones).
- Include position as a feature or test separate models by position.
- Build features from earlier games only, so the model never sees future information.
- Scoring is skewed with many low games, which may make a log-transformed target worth trying.
- Home/away and game conditions are worth testing as features, but the EDA alone does not show that they improve predictions.
