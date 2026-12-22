## Data Provenance and Acquisition   
**Source:**   
API URLs:  
1. Historical game data: [Historical](https://site.web.api.espn.com/apis/common/v3/sports/football/nfl/athletes/{pid}/gamelog)  
2. Current standings: [Current](https://site.api.espn.com/apis/v2/sports/football/nfl/standings) 
3. Next game schedule: [Next Game](https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams/{team_abbr_lower}/schedule)
4. Historical fantasy data (actual and projected weekly fantasy points): [2025 Fantasy Player Data](https://lm-api-reads.fantasy.espn.com/apis/v3/games/ffl/seasons/2025/segments/0/leaguedefaults/3?view=kona_player_info)
5. Game conditions (stadium, roof, surface, weather): nflverse schedules, loaded with the `nflreadpy` Python package (`nfl.load_schedules(seasons=2025)`)
   
**Date accessed:** 10/12/2026 (nflverse schedules: 10/15/2026). Results will change over time as new games are added.  
**License/term:** No formal license. The ESPN endpoints (Sources #1–#4) are public but undocumented, and ESPN's Terms of Use apply. The nflverse schedule data (Source #5) is openly published by the nflverse project.  
**Geographic and time coverage:** No geographic criteria. Covers the 2025 NFL regular season (weeks 1–18).  
**Approximate size:** The final cleaned dataset (`data/df_final.csv`) has 7,572 rows and 81 columns covering 685 players (QB, RB, WR, TE, K) and all 18 regular-season weeks. It is about 2.5 MB on disk and 5.9 MB in memory. The underlying game log CSV is about 1.6 MB.  
**Unit of observation:** One row is one player's game in the 2025 regular season (a player-game).  
**Why each source fits the research question, and what it is missing:**  
- Historical game data: Shows how each player has performed in past games, which is the main input for predicting their next score. It does not say who the player faces next or how strong that opponent is.  
- Current standings: Gives team ranks, which helps show how hard a player's next matchup will be. It only gives end-of-season totals, not a team's rank at the time of each game.  
- Next game schedule: Tells us who each player plays next. It contains nothing beyond the schedule, so the other sources fill in the rest.  
- Historical fantasy data: Gives the actual fantasy points each player scored each week (what we want to predict) and ESPN's projection for that week (the baseline we compare against). It does not include game stats, so we join it with Source #1. Some player-weeks have no projection; we fill most of these with the player's median projection (see Data Cleaning).  
- Game conditions: Weather, roof type and playing surface can affect performance (for example, wind lowers passing and kicking output). It has no player-level data, and temperature and wind are not recorded for dome or closed-roof games, so we fill these in during cleaning.  
**Describe the acquisition method:** API (Sources #1–#4 through `requests` in `src/data_extract.py` and `src/import_hist.py`; Source #5 through the `nflreadpy` package)  

## Exploratory Data Analysis
A summary of `notebooks/FINAL_EDA.ipynb`, which uses `data/df_final.csv`. Figures are saved in `figures/`.

**Dataset overview:** 7,572 player-game rows for 685 players over 18 weeks: WR 2,806, RB 1,808, TE 1,739, QB 676 and K 543. There are no duplicate `player_id`/`season`/`week` keys and no fully duplicated rows. Stat columns that do not apply to a position are mostly missing (for example, passing stats are missing for about 91% of rows and kicking stats for about 93%). The defensive stat columns (tackles, stuffs, passes defended, interception returns) are missing for all but one row, so they are not useful for this project.

**Fantasy points (target):** No missing values. Mean 6.53, median 3.92, standard deviation 7.60, range −3.06 to 55.40, skewness 1.48. The distribution is right-skewed: 71.9% of rows are positive, 27.0% are exactly zero and 1.2% are negative.

<img src="static/assets/img/Fantasy_score_categories.png" alt="plot" style="display: block; width: 80%; margin: 1rem auto;">


**By position**: Zero scores are most common for TEs (40.5%) and WRs (30.9%), and rare for kickers (3.1%) and QBs (4.1%).

<img src="static/assets/img/dist_fantasy_pts_by_pos.png" alt="plot" style="display: block; width: 80%; margin: 1rem auto;">
    
    
| Position | Rows | Mean | Median | Std. dev. |
| --- | --- | --- | --- | --- |
| QB | 676 | 13.11 | 13.11 | 9.48 |
| K | 543 | 8.27 | 8.00 | 4.80 |
| RB | 1,808 | 6.67 | 3.60 | 8.07 |
| WR | 2,806 | 5.97 | 3.40 | 7.22 |
| TE | 1,739 | 4.16 | 1.70 | 5.81 |
    
        
Scoring differs a lot by position, so position should be a model feature or models should be built or evaluated per position.

**Weekly trend**:

<img src="static/assets/img/avg_med_fantasy_pts.png" alt="plot" style="display: block; width: 80%; margin: 1rem auto;">

The weekly mean stays between about 5.8 (week 18) and 7.1 (week 5), and the median between 3.3 and 4.6. There is no clear upward or downward trend. The number of rows per week changes (362 to 447) because of bye weeks and player participation.

**ESPN projections as a baseline**:

<img src="static/assets/img/proj_vs_actual_fantasy_pts.png" alt="plot" style="display: block; width: 80%; margin: 1rem auto;">

Across the 7,542 rows with a projection, projected and actual points have a correlation of 0.709, a mean absolute error (MAE) of 3.70 points and a mean error (actual − projected) of −0.19. These numbers include the projections filled with `med_proj_pts`.

    
| Position | ESPN MAE | Mean signed error (projected − actual) | Boom (≥5 above) | Near projection | Bust (≥5 below) |
| --- | --- | --- | --- | --- | --- |
| QB | 5.53 | 0.33 | 19.9% | 55.3% | 24.8% |
| WR | 3.83 | 0.45 | 12.7% | 71.4% | 16.0% |
| K | 3.82 | −0.34 | 16.9% | 70.5% | 12.5% |
| RB | 3.67 | 0.18 | 12.7% | 72.3% | 15.1% |
| TE | 2.79 | −0.13 | 11.0% | 82.1% | 6.9% |

    
<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap; margin: 1rem 0;">
  <div style="flex: 1 1 300px;">
    <img src="static/assets/img/dist_proj_err_by_pos.png" alt="Distribution of ESPN projection error by position" style="width: 100%;">
  </div>
  <div style="flex: 1 1 300px; display: flex; flex-direction: column; gap: 16px;">
    <img src="static/assets/img/proj_error_ESPN.png" alt="ESPN projection error" style="width: 100%;">
    <img src="static/assets/img/dist_espn_proj_err.png" alt="Distribution of ESPN projection error" style="width: 100%;">
    <img src="static/assets/img/boom_vs_bust.png" alt="Boom vs. bust rates by position" style="width: 100%;">
  </div>
</div>

Projection errors are centered near 0 for every position, so ESPN is not consistently too high or too low. QBs have the largest errors and the most boom and bust weeks, but they also score the most points, so a fixed 5-point cutoff makes their rates look higher than they really are.

**Home vs. away**:

<img src="static/assets/img/home_vs_away.png" alt="plot" style="display: block; width: 80%; margin: 1rem auto;">

3,904 home rows and 3,668 away rows. Home averages are slightly higher for K (8.60 vs 7.91), QB, RB and WR, and slightly lower for TE (4.13 vs 4.20). The distributions overlap heavily, so any home-field effect is small.

**Modeling implications:**
- Use ESPN's projections as the baseline to beat, with time-ordered validation (train on earlier weeks, test on later weeks).
- Include position as a feature or evaluate models separately by position.
- Build features from earlier weeks only (lagged stats). Same-week stats, season-wide medians and end-of-season defense ranks would leak future information.
- Home/away and game conditions are worth testing as features, but the EDA alone does not show that they improve predictions.
