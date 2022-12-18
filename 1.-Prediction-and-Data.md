# Prediction
The goal of this project is to build a model that can predict if the home team will win for any given baseball game. The response variable I will be using is HomeTeamWins, which is simply a slightly modified version of the winner_home_or_away field from the boxscore table. HomeTeamWins is a boolean response variable where 1 indicates that the home team won, and 0 indicates that it didn't.

The original use case for this dataset was to build a model that would be accurate enough to "safely" gamble on baseball games with. As a baseball fan myself, I've also found it interesting to see what factors seem to be most valuable in predicting a team's success. 

# Data

The data I used for this project mostly comes from the baseball database that Dr. Julien Pierret provided to the class. The database contains data from every game played between 2007 and late June 2012, including Spring Training and postseason games. For my project, I used the following tables:  
* pitcher_counts
* team_batting_counts
* game
* boxscore

### pitcher_counts Table

From the pitcher_counts table, I used the following fields:
* game_id
* team_id
* homeTeam
* startingPitcher
* outsPlayed
* atBat
* Hit
* Hit_By_Pitch
* Home_Run
* Strikeout
* Walk
* pitchesThrown

### team_batting_counts Table

From the team_batting_counts table, I used the following fields:
* game_id
* team_id
* homeTeam
* finalScore
* opponent_finalScore
* atBat
* Hit
* Double
* Hit_By_Pitch
* Home_Run
* Intent_Walk
* Single
* Strikeout
* Triple
* Walk

### game and boxscore Tables
From the game table, I used local_date. From the boxscore table, I used winner_home_or_away.

# Data Conversions
The baseball database was created in MariaDB using the provided baseball.sql file and loaded into Python using SQLAlchemy. Additional table creation and data organization will be discussed in the Feature Engineering section. 

An issue I ran into regarding the data was an 'incomplete' picture from the innings data. While there is data pertaining to innings in the provided database, it isn't as precise as I would have liked. If a pitcher gets taken out of the game after getting through 2 outs in the 5th inning, you would say that he pitched "4 and 2/3 innings". From what I could tell, the baseball database did not account for partial innings. For this reason, I decided to calculate it myself using the number of outs played divided by 3. In this example, the pitcher would have played 14 outs, so 14 / 3 would equal 4 2/3 innings pitched. Innings pitched will be abbreviated as IP from here on out.