# IPL Data Analysis & Insights (2008 - 2025)

An in-depth exploratory data analysis (EDA) of the Indian Premier League (IPL) from its inaugural season in 2008 through the 2025 season. This project goes beyond basic aggregate stats to uncover tactical insights about pitch behavior, match outcomes, team strategies, and individual performance.

## Key Insights
* **The Powerplay Factor:** Winning the Powerplay (first 6 overs) strongly correlates with winning the match (**64.5%** win rate). Conversely, conceding early wickets is highly penalizing; losing 2+ wickets in the first 3 overs drops a team's win rate to under **31%**.
* **Batting First vs. Chasing:** Across all matches, chasing teams hold a slight edge (winning **53%** of matches). However, this is highly venue-specific. At Jaipur and Sharjah, chasing win rates exceed **64%** due to dew and small boundaries. In contrast, slower surfaces like Chennai (Chepauk) and Pune favor batting first, yielding **56%+** win rates for teams defending.
* **Pitch Characteristics:** Wicket distributions act as a fingerprint for pitch behavior. Chepauk features the highest stumping percentage (**3.90%**), confirming its spin-friendly nature. Mohali has the highest bowled percentage (**18.80%**), reflecting its true pace and bounce.
* **Centurion Impact:** Scoring a century yields a **75.5%** chance of victory. While it's a massive advantage, a quarter of all centuries still end in a losing cause in the high-scoring modern era.
* **Discipline vs. Impact:** Conceding fewer extras (wides and no-balls) has practically zero correlation with winning the match (**50.7%** win rate for the more disciplined team), indicating that wicket-taking and boundary rates far outweigh minor bowling errors.

## Data Cleaning & Hurdles Resolved
Real-world cricket datasets are notoriously messy. The following data quality issues were resolved in the pipeline:
1. **Venue Standardization:** Standardized duplicate and sponsored venue names (e.g., merging split records like *Wankhede Stadium, Mumbai* and *Wankhede Stadium* or *Feroz Shah Kotla* and *Arun Jaitley Stadium*). This affected match counts and average scores significantly.
2. **Super Over Mitigation:** Filtered out Innings 3, 4, 5, and 6 (Super Overs) from average innings score and run-rate calculations to prevent deflating averages.
3. **Outlier Filtering:** Applied a statistical threshold (minimum 10 matches hosted) for all venue-based queries to prevent single-match outliers (like a new stadium hosting 1 game where 218 was scored) from skewing the rankings.
4. **Tie & Abandoned Match Cleansing:** Filtered out 'no result' and tied matches from the denominator when computing chasing win rates.

## Notebook Structure
The analysis is structured into 33 questions covering:
* **Seasons & Trends:** Evolution of run rates, 200+ scores, and toss advantage.
* **Team Strategy:** Win percentages, chasing capability, and powerplay impact.
* **Venue Dynamics:** Average scores, chasing win rates, sixes per match, and pitch characteristics (spin vs. pace).
* **Player Performance:** Prolific partnerships, death overs strike rates (finishers), death overs economy, and century conversion rates.

## Visualizations Used
We avoided basic, repetitive bar charts by utilizing:
* **Distribution Charts:** Boxplots and Violin plots to analyze score distributions and spreads by season and venue.
* **Density Overlay Plots:** Kernel Density Estimations (KDE) to visualize first-innings score distributions for wins vs. losses.
* **Donut Charts:** Clean percentage splits for win rates and toss advantages.
* **Point & Lollipop Plots:** High-contrast visuals showing team metrics and venue win biases.
* **Heatmaps:** Multi-dimensional correlation of scores, toss decisions, and wicket types across venues.

## Setup & Execution
1. Clone the repo and install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
2. Open the Jupyter Notebook:
   ```bash
   jupyter notebook IPL.ipynb
   ```
