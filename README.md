# nba-players-data-analysis
A simple SQL project that digs into NBA player stats to find trends and interesting insights.
  
**Tool:** SQL  
**Dataset Source:** [NBA Players Dataset](https://gist.github.com/pamelafox/6cda1115e2bcbc43e62cf4ff9d4158c7)

---

## 📘 Overview
This project explores data about NBA players to understand their physical attributes, team distribution, and career history.  
Using SQL queries, I analyzed player height, weight, position, draft year, and experience in the league to uncover patterns and insights.

---

## 🎯 Project Goals
- Find average, minimum, and maximum player heights and weights.  
- Identify the most common positions in the league.  
- Determine which teams have players with the longest average careers.  
- Filter players based on age, draft year, and weight.  
- Rank pre-draft teams that produced the most NBA players.

---


## 📊 Summary of Findings
1. **Player size variation:** The average player height is around **201 cm** and the average weight is **101 kg**, showing a mix of builds depending on position.  
2. **Position dominance:** Guards are the most common, with over 30 players in that role across the league.  
3. **Team experience:** Some teams, like the **Lakers**, have players who stay longer in the league, with an average of over **8 seasons**.  
4. **Young and heavy players:** A few players under 25 or drafted after 2015 weigh **115 kg**, showing how newer players often bring different builds to the game.  
5. **Career longevity:** Players like **Tim Duncan** and **Reggie Miller** stand out for having played **17 seasons**, highlighting endurance and consistency.  
6. **Pre-draft strength:** Certain high schools and colleges, like **St. Vincent–St. Mary High School**, have produced multiple NBA players.

---

## 🧩 SQL Queries Used

### 1. Average, Maximum, and Minimum Height and Weight
```sql
SELECT 
  AVG(height_cm) AS avg_height_cm,
  MAX(height_cm) AS max_height_cm,
  MIN(height_cm) AS min_height_cm,
  AVG(weight_kg) AS avg_weight_kg,
  MAX(weight_kg) AS max_weight_kg,
  MIN(weight_kg) AS min_weight_kg
FROM players;
```

### 2. Number of Players in Each Position (Only Positions with More Than 30 Players)
```sql
SELECT position, COUNT(*) AS Total_players
FROM players
GROUP BY position
HAVING COUNT(*) > 30;
```

### 3. Average Number of Seasons Played by Players from Each Team
```sql
SELECT Team, AVG(Seasons_in_league) AS Average_Seasons
FROM players
GROUP BY Team;
```

### 4. Players Under 25 or Drafted After 2015 Who Weigh 115 kg
```sql
SELECT player, age, draft_year, weight_kg
FROM players
WHERE (age < 25 OR draft_year > 2015) AND weight_kg = 115;
```

### 5. Players Ranked by Number of Seasons Played
```sql
SELECT player, seasons_in_league
FROM players
ORDER BY seasons_in_league DESC;
```

### 6. Top 20 Pre-Draft Teams That Produced the Most NBA Players
```sql
SELECT predraft_team, 
  COUNT(*) AS totalpredraft_players
FROM players
GROUP BY predraft_team
ORDER BY totalpredraft_players DESC
LIMIT 20;
```

## Outcome

Through this project, I improved my ability to:

- Write and organize SQL queries for real datasets.

- Summarize results clearly and draw practical conclusions.

- Understand how to use SQL for sports and performance analytics.
