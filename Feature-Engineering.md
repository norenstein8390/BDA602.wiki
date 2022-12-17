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
* innings pitched (IP) (not really a "rate stat", but including here since I calculated it myself) - outs played / 3
* walks and hits per inning pitched - (walks + hits) / innings pitched  
* batting average against (BAA) - hits / at bats
* strikeout-to-walk ratio (KBB) - strikeouts / walks

While there is data pertaining to 'innings' in the provided database, it isn't as precise as I would have liked. If a pitcher gets taken out of the game after getting through 2 outs in the 5th inning, you would say that he pitched "4 and 2/3 innings". From what I could tell, the baseball database did not account for partial innings. That's why I calculate it myself using the number of outs played divided by 3. In this example, the pitcher would have played 14 outs, so 14 / 3 would equal 4 2/3 innings pitched. 

