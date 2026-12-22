## Background and Related Work

These related projects helped us frame our project and build on similar work.

### 1. Fernandes et al. — Predicting Plays in the National Football League

This paper uses play-by-play data and compares several machine learning models for predicting whether the next NFL play will be a pass or a run. It is broader than fantasy football, but it shows that NFL performance can be modeled with machine learning. It also uses game-situation data beyond past performance, which helped us think about what kinds of data we would need to predict player scores.

Fernandes, C. J., Yakubov, R., Li, Y., Prasad, A. K., & Chan, T. C. Y. (2020). Predicting plays in the National Football League. Journal of Sports Analytics, 6(1), 35–43. https://doi.org/10.3233/JSA-190348

### 2. Mahoney & Paniak — Optimal Lineup Creation for Daily Fantasy Football

This project has a goal similar to ours, but it only uses past player performance. It builds a neural network to predict fantasy points, which helped us understand how well historical data alone can predict scoring and what kind of model might fit our goal.

Mahoney, J. M., & Paniak, T. B. (2023). Method and validation for optimal lineup creation for daily fantasy football using machine learning and linear programming. arXiv. https://doi.org/10.48550/arXiv.2309.15253

### 3. Williams — Inside the Huddle: Reproducing ESPN Player Projections Using Public Data

This Princeton senior thesis uses XGBoost and public data to predict weekly fantasy points for running backs, wide receivers, and tight ends (32,900 player-weeks from the 2022–2025 seasons). It gave us a framework for comparing our model against ESPN's projections and helped with model selection and with deciding what data was available to us.

Williams, J. (2026). Inside the huddle: Reproducing ESPN player projections using public data [Senior thesis, Princeton University]. Princeton University. https://theses-dissertations.princeton.edu/entities/publication/d6981488-f30c-47ce-8f06-b6c3e98f2578
