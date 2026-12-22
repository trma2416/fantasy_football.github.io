## **Purpose:**
The purpose of this project is to help fantasy football managers decide which players to start and which to bench. NFL games happen every week, so managers have to make these decisions every week based on how many points they expect each player to score.

## **Key Stakeholders:**
Around 30–40 million people in the US play fantasy football each year, and they are the main group who could benefit from this project. Two of the three people on our team also play and would use it each week.

## **Currently done & its gap:**
ESPN already provides a projected fantasy score for every player. However, every game is different, and many factors can affect a player's score. For example, a player might score more when a certain teammate plays, when the opposing defense is weak, or depending on the weather. We built our own features from these kinds of factors to see if a model could predict scores better than ESPN. We also planned to scrape news about specific players, but decided not to because it would have taken more time than we had.

## **Blueprint visual:**
<img src="static/assets/img/Introduction visual.jpg" alt="Introduction Visual" width="50%">

## **Blueprint explanation:**
The image above shows the overall plan for our project. First, we decided which features we wanted. Next, we collected box score data and historical fantasy data and analyzed it to connect our features to the data. Then we trained models that use this information to predict fantasy scores. These predicted scores can then be used to decide whether to start or bench a player.

## **Research Questions:**
- Predictive Accuracy: Can machine learning models predict weekly fantasy points more accurately than ESPN's projections?
- Model Performance: How does XGBoost compare to Multiple Linear Regression for predicting weekly fantasy points?
- Player Similarity: Does grouping similar positions and training a model for each group predict better than one model for all players?
- Feature Contribution: How much do past player stats, categorical variables, engineered features, and weather each help predict weekly fantasy points?
