# NBA Salary Analysis

Are NBA players paid fairly for their performance? A Python notebook looking at 2025-26 salaries against player stats.

Notebook: [`NBA_Salaries.ipynb`](NBA_Salaries.ipynb)

## What it does
- Merges player stats with salaries and keeps players with 20+ games (397 players)
- Compares how strongly points, rebounds, assists, minutes and age track salary
- Fits a regression of salary on points per game and looks at the residuals
- Uses a permutation test and a bootstrap to compare younger (25 and under) and older players

## Main results
- Points per game had the strongest correlation with salary of the stats tested (r = 0.75)
- The points-only regression had an RMSE of about $8.9 million, so scoring leaves a lot unexplained
- Players 25 and younger were paid about $6.4 million less relative to their scoring (permutation test p ≈ 0.001; 95% bootstrap CI $4.7 to $8.1 million)
- By this model, Keyonte George was the most underpaid player (23.6 points per game on $4.28 million) and Paul George the most overpaid (17.3 points per game on $51.67 million)

![Scatter plot of 2025-26 salary against points per game, with a red regression line](salary_vs_points.png)

Each dot is a player, and the red line is the salary the model predicts from points per game alone. Dots above the line are paid more than their scoring predicts, dots below are paid less.

## Data check
Checked against Basketball-Reference on Dec 29, 2026: 388 of 397 salaries match exactly.

## Tools
Python, babypandas, NumPy, Matplotlib, Google Colab

## Running it
The notebook asks you to upload two files. Use [`nba_stats.csv`](nba_stats.csv) and [`nba_salaries.csv`](nba_salaries.csv) from this repo.

## Limitations
The model ignores defense, injuries and contract type, covers one season, and measures error on the same data it was fit to. The data comes from unofficial sources. Correlation is not causation.
