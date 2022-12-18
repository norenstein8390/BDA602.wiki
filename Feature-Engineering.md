# Generating Features

### Counting Stats
In baseball, counting stats are stats that can be counted or summed. These are taken essentially straight from the team_batting_counts and pitcher_counts tables. Listed below are the specific counting stats that I used (along with the abbreviations, when applicable):  

Batting:
* doubles
* triples
* home runs (HR)
* walks (BB)
* strikeouts (K)
* runs scored (R) 
 
Pitching:
* walks (BB)
* strikeouts (K)
* home runs (HR)
* pitches thrown (PT)

### Rate Stats
In baseball, rate stats are stats that are calculated using division. Listed below are the specific rate stats that I calculated, along with their calculations:

Batting:
* batting average (BA) - hits / at bats
* on-base percentage (OBP) - (hits + walks + hit by pitch) / (at bats + walks + hit by pitch + sacrifice flies)
* slugging percentage (SLG) - (singles + doubles * 2 + triples * 3 + home runs * 4) / at bats
* on-base percentage + slugging percentage (OPS) - OBP + SLG

Pitching:
* walks and hits per inning pitched - (walks + hits) / innings pitched  
* batting average against (BAA) - hits / at bats
* strikeout-to-walk ratio (KBB) - strikeouts / walks
* run average (RA) - runs allowed * 9 / innings pitched

### Sabermetrics (or Advanced Stats)
Sabermetrics is the study of baseball using statistics. Sabermetrics have really come to prominence in the 21st century and new, more complex statistics are used to evaluate players every year. Many of these metrics require data that go beyond the scope of the provided database, but I still wanted to try my hand at calculating an advanced stat for pitchers and an advanced stat for batters using data that I had to provide myself from a different source.

#### Weighted On-Base Average
Weighted On-Base Average (wOBA) measures how often a player gets on base while assigning a weight to each potential outcome. The idea is that some methods of getting on base are inherently more valuable than others. For example, drawing a walk and hitting a home run are both considered as "getting on base", but a home run is much more valuable to your team. For that reason, a home run will have a higher weight assigned to it than a walk. The formula is as follows:

(wBB * UBB + wHBP * HBP + w1B * 1B + w2B * 2B + w3B * 3B + wHR * HR) / (AB + BB - IBB + SF + HBP)

Where:
* UBB - unintentional walks
* HBP - hit by pitches
* 1B - singles
* 2B - doubles 
* 3B - triples
* HR - home runs
* AB - at bats
* BB - walks
* IBB - intentional walks
* SF - sacrifice flies  
* anything with 'w' at the front is a weight. 

The weights are calculated using the average run expectancy of each outcome, and they are adjusted every year. I won't get too deep into the concept of run expectancy, but it's essentially what I described with the above example. wOBA is often compared to OPS, since OPS is the "older" way of trying to measure how often a batter gets on base, combined with the value of each time they get on base. I wanted to see how different they really are and if wOBA could potentially be a more predictive factor than OPS.

#### Fielding Independent Pitching 
Fielding independent pitching (FIP) measures a pitcher's performance based on the outcomes a pitcher has the most control over: strikeouts (K), unintentional walks (UBB), hit by pitches (HBP), and home runs (HR). In baseball, there are any number of possible factors that could affect a ball that's put into play. These factors include things such as a batter's sprint speed, a fielder's defensive ability, where the ball is hit, and even the weather. FIP attempts to isolate a pitcher's individual performance by removing events that could be affected by these factors. The formula is as follows:

((13 * HR + 3 * (BB + HBP) - 2 * K) / IP) + FIP constant

The FIP constant, like the weights used in wOBA, is adjusted every year. It is a factor of the league average of each of these outcomes for the given year, as well as the league earned run average (ERA). 

#### final_constants Table
I created a table to include the wOBA weights and the FIP constant for each year in our data. As I said, I wanted to include one batting sabermetric and one pitching sabermetric that would have been impossible to calculate using only the data provided in the baseball database. The final_constants table can be seen here: 
<img width="726" alt="Screen Shot 2022-12-17 at 12 46 52 PM" src="https://user-images.githubusercontent.com/89600324/208265449-61e9b7bb-4395-4811-9273-e525c148f56b.png">

These values were obtained from FanGraphs: https://www.fangraphs.com/guts.aspx?type=cn

### Run Differential
Run differential (RDIFF) doesn't really fit into any of the other categories. Its calculation is simply runs scored minus runs allowed. I chose this as a feature because there has been discussion surrounding it for a while now among baseball fans. People can't seem to decide how insightful of a number it is, or if it's even insightful at all. Logically, it would make sense that teams that win a lot would have a highly positive RDIFF, since you have to outscore your opponent to win a game. However, RDIFF can be heavily influenced by outliers. You can win 5 games in a row by 1 run, but if you lose your next game by 10, all of a sudden your run differential over that time is negative. All that aside, I thought it would be fun to include to see if it really has any predictive value.  

### Additional Notes
I first had to decide on a time frame to use. I experimented with many options, including 7 days, 10 days, 30 days, 93 days, and the full year. I ended up using a 107 day rolling period. I arrived at 107 days by a miscalculation actually. According to Major League Baseball (MLB), the regular season typically consists of 187 days, typically 183 before 2018. My first mistake was using 187, instead of 183, since all of our data is before 2018. I calculated that a team plays a game approximately once every 1.15 days, and I wanted to try a half season of data. I multiplied 1.15 by 93 (half of 187), and got 107, even though 187 is already measured in days, and not games. Ultimately, using 107 days as my rolling time frame provided the best results consistently, better than 93 days even, so I decided to stick with it. 

Next I decided to split the pitching features by starters and relievers. I originally used each game's collective pitching stats, but I found I could distinguish between starters and relievers and got better results doing it that way. 

I generated features for both the home and away team, and then also included the differenced features as well. For example, I now had the home batting home runs, away batting home runs, and the difference between the two. Ultimately, I began with 93 total features:  
* 11 batting, 9 starting pitchers, 9 relief pitchers, 2 miscellaneous (RDIFF and RA) - 21 total
* split by home, away, and difference - 93 total

# Analyzing "My" Features

The features that I am personally interested in are wOBA and FIP, since I had to add extra data to calculate them. I also want to see if these advanced metrics are any more predictive that other features. I am also interested in RDIFF, since I have had to endure baseball fans arguing about it online so many times before. I've selected the plots from the best versions of wOBA, FIP, and RDIFF (depending on p-value), but the other plots can be found in all_features_report.html if you run the provided code using Docker. Also, the values provided below for RF VarImp are when using all 93 features. 

### wOBA (Home Batters)
<img width="1395" alt="Screen Shot 2022-12-17 at 2 11 36 PM" src="https://user-images.githubusercontent.com/89600324/208267789-a0fc7965-b826-4aa5-b83e-f667973b58e7.png">
<img width="1407" alt="Screen Shot 2022-12-17 at 2 11 53 PM" src="https://user-images.githubusercontent.com/89600324/208267796-1bc59a9d-86f7-4622-a5ca-3dd724fa45dd.png">
<img width="1344" alt="Screen Shot 2022-12-17 at 2 12 10 PM" src="https://user-images.githubusercontent.com/89600324/208267804-92ac3cee-03ec-488a-9981-d688d904fd05.png">
<img width="1398" alt="Screen Shot 2022-12-17 at 2 12 24 PM" src="https://user-images.githubusercontent.com/89600324/208267808-4c5267c3-be96-485c-9cc4-4770c09a0f35.png">

t-score: 3.650643  
p-value: 0.000262   
RF VarImp: 0.010091   
MWR Unweighted: 0.000646   
MWR Weighted: 0.000458

Most correlated with home batters OPS (Pearson's r: 0.994432)
<img width="1341" alt="Screen Shot 2022-12-17 at 2 19 19 PM" src="https://user-images.githubusercontent.com/89600324/208267955-7a0f44de-1d82-4c73-9360-655bf0e79c48.png">

Best brute force combination with home bullpen BB (MWR Unweighted: 0.024449, MWR Weighted: 0.003099)
<img width="1415" alt="Screen Shot 2022-12-17 at 2 22 48 PM" src="https://user-images.githubusercontent.com/89600324/208268027-e073da42-7e3e-42a1-b81e-5e4e8adbe0b2.png">

### FIP (Away Starting Pitchers)
<img width="1401" alt="Screen Shot 2022-12-17 at 2 24 43 PM" src="https://user-images.githubusercontent.com/89600324/208268070-8a7758ca-dcc0-4ea1-b125-f182bd532a41.png">
<img width="1405" alt="Screen Shot 2022-12-17 at 2 24 55 PM" src="https://user-images.githubusercontent.com/89600324/208268075-59af6e05-4807-4a7e-91a6-957e685a1529.png">
<img width="1351" alt="Screen Shot 2022-12-17 at 2 25 10 PM" src="https://user-images.githubusercontent.com/89600324/208268084-6cce30e1-1bf4-420a-992f-eb8b5f139488.png">
<img width="1406" alt="Screen Shot 2022-12-17 at 2 25 22 PM" src="https://user-images.githubusercontent.com/89600324/208268093-0d546c64-3fe3-4bbd-890c-47573e8b4a85.png">

t-score: 3.566971
p-value: 0.000361  
RF VarImp: 0.011381  
MWR Unweighted: 0.000759   
MWR Weighted: 0.000449

Most correlated with away starting pitchers WHIP (Pearson's r: 0.533476)
<img width="1347" alt="Screen Shot 2022-12-17 at 2 29 56 PM" src="https://user-images.githubusercontent.com/89600324/208268233-f3c88500-5a53-4f0b-b688-cc9fd9a7dfe1.png">

Best brute force combination with home bullpen BB (MWR Unweighted: 0.019753, MWR Weighted: 0.002423)
<img width="1409" alt="Screen Shot 2022-12-17 at 2 32 45 PM" src="https://user-images.githubusercontent.com/89600324/208268311-6425f67c-320e-417b-92c1-a33dda55b359.png">

### FIP (Differenced Bullpen)
<img width="1400" alt="Screen Shot 2022-12-17 at 2 35 05 PM" src="https://user-images.githubusercontent.com/89600324/208268369-1111396d-6a94-413f-9301-bbfdd737c7dd.png">
<img width="1408" alt="Screen Shot 2022-12-17 at 2 35 33 PM" src="https://user-images.githubusercontent.com/89600324/208268378-42262eb0-af0c-4824-8a4b-fbd69c9194a3.png">
<img width="1347" alt="Screen Shot 2022-12-17 at 2 35 51 PM" src="https://user-images.githubusercontent.com/89600324/208268393-09438bb9-bf78-4725-9c63-253b8186ad8e.png">
<img width="1405" alt="Screen Shot 2022-12-17 at 2 36 06 PM" src="https://user-images.githubusercontent.com/89600324/208268406-597e108e-821b-4f19-8271-8726bc460f0d.png">

t-score: -1.695666  
p-value: 0.089949  
RF VarImp: 0.011244   
MWR Unweighted: 0.000301   
MWR Weighted: 0.000213  

Most correlated with differenced runs allowed (Pearson's r: 0.573285)
<img width="1354" alt="Screen Shot 2022-12-17 at 2 38 29 PM" src="https://user-images.githubusercontent.com/89600324/208268455-8b8272f0-e6eb-4aca-b5c6-771a3e432594.png">

Best brute force combination with home bullpen IP (MWR Unweighted: 0.021947, MWR Weighted: 0.002407)
<img width="1409" alt="Screen Shot 2022-12-17 at 2 40 00 PM" src="https://user-images.githubusercontent.com/89600324/208268502-8e1b57c9-50ad-431e-b375-8477320ed964.png">

### RDIFF (Differenced)
<img width="1421" alt="Screen Shot 2022-12-17 at 2 41 19 PM" src="https://user-images.githubusercontent.com/89600324/208268524-789d714b-6ef8-46c2-b80f-5d3bd0521b9e.png">
<img width="1412" alt="Screen Shot 2022-12-17 at 2 41 32 PM" src="https://user-images.githubusercontent.com/89600324/208268534-0e9c1698-279b-4a53-ad7a-dfc14de615a0.png">
<img width="1343" alt="Screen Shot 2022-12-17 at 2 41 47 PM" src="https://user-images.githubusercontent.com/89600324/208268550-c5a1f9bc-1172-4b91-8917-e6dee80b6c4d.png">
<img width="1400" alt="Screen Shot 2022-12-17 at 2 42 00 PM" src="https://user-images.githubusercontent.com/89600324/208268557-0b95ac96-58da-4763-b1da-50bb6ce8a587.png">

t-score: 9.239106  
p-value: 0.000000  
RF VarImp: 0.011907  
MWR Unweighted: 0.002755   
MWR Weighted: 0.001635  

Most correlated with differenced batters runs allowed (Pearson's r: 0.646510)
<img width="1356" alt="Screen Shot 2022-12-17 at 2 43 45 PM" src="https://user-images.githubusercontent.com/89600324/208268607-c3793741-182d-43d1-9b15-aa23abc4770d.png">

Best brute force combination with home bullpen K (MWR Unweighted: 0.041329, MWR Weighted: 0.004611)
<img width="1414" alt="Screen Shot 2022-12-17 at 2 44 38 PM" src="https://user-images.githubusercontent.com/89600324/208268634-9d809087-a0c0-47f4-9b13-8e49d6f4f5d7.png">

### Discussion
wOBA ended up being a predictive feature for the home batters and the differenced batters. Interestingly, wOBA for the away batters is one of the least predictive features of the 93 with a p-value of 0.551010. Also of note is that wOBA is extremely highly correlated with OPS. This is not unexpected, as the two metrics are essentially trying to measure the same thing. However, I didn't expect wOBA and OPS to have a correlation value of over 0.99 for all three instances. The individual components of OPS (OBP and SLG) are also highly correlated with wOBA, although not nearly to the same extent as OPS is. Ultimately, none of the three versions of wOBA were used in the final feature set, but the home and differenced versions were still relatively good features overall.

FIP is an interesting case because only two of the six total versions (between starting pitchers and bullpen) were predictive, but they were ranked very highly in terms of p-value. The away and differenced starting pitchers version of FIP both had p-values under .01, while the next best version (differenced bullpen FIP) was up at .09. Again, none of the six versions of FIP were used in the final feature set, but away and differenced starting pitchers version were still very predictive features overall. More so than the previously mentioned versions of wOBA. 

RDIFF, on the other hand, ended up being a very powerful feature in all three instances. At 6 decimals, the p-value for all three versions of RDIFF was 0.0, and they also had some of the most clear plots in showing the relationship between the feature and the response. RDIFF was also not very correlated with any of the other features. While it is susceptible to outliers, it seems that RDIFF truly is a simple and helpful indicator of a team's success, and teams with higher RDIFFs typically win more than those with low ones. All three versions of RDIFF will appear in the final feature set.
