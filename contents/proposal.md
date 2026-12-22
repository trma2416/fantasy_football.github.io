# **Problem & Goal:** 
We want a model that helps us decide which players to start and which to drop from our team. The model's output is a player's predicted fantasy score for their next game, built from historical box score data. Anyone who plays fantasy football can benefit from it. Scores usually fall between 0 and 60. Negative scores are possible but rare, and scores above 30 are uncommon.

# **Planned data source(s):** 
Our main data source is ESPN. We planned to scrape historical box score data, and in the end we pulled three seasons (2024–2026) from ESPN's public API. Some important variables are touchdowns, receiving and rushing yards, completed passes, receptions, and the opposing team's defense rank. Some example pages:
- https://www.espn.com/nfl/player/gamelog/_/id/3139477/patrick-mahomes
- https://www.espn.com/nfl/scoreboard
- https://www.pro-football-reference.com/players/M/MahoPa00/gamelog/2023/

# **Current questions:**
The two main questions at the start were which features we needed to engineer and which model would work best.

# **Major constraints:** 
We had three major constraints:
- Respecting ESPN's rate limits when collecting data: we limited our requests to a maximum of 8 at a time.
- Handling invalid, missing, or outlier data: covered in the Data Cleaning section of Data Exploration.
- Older data being less useful because players change teams: we considered giving older seasons less weight, but decided not to because it could add its own bias.
