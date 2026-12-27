# Task 1: IPL Stats Explorer

This is my Task 1 submission for the Ascent Labs Data Science Internship. In this notebook, I explored 19 seasons of IPL match data (2008 to 2026) using Python and Pandas to look at team wins, scoring trends, high-scoring venues, and toss decisions.

## About the Data

The dataset (`ipl_matches.csv`) has 1,243 rows and 20 columns, with one row per match.

Checking the missing values first showed that none of them are actual data errors:

* `winner` and `player_of_match` have 9 missing values each, which matches the 9 no-result matches.
* `second_innings_runs` and `second_innings_wickets` are empty in 6 rows where the match ended before the second innings started.
* `win_by_runs` (685 missing) and `win_by_wickets` (583 missing) are never filled together. Out of 1,218 normal matches, 558 were won by runs and 660 by wickets. Both are blank in the 16 Super Over ties and 9 no-result games.
* There are 23 DLS-affected matches in the dataset.

## What I Found

**Most wins by team** Mumbai Indians have the most wins overall with 157, followed by Chennai Super Kings (148), Royal Challengers Bengaluru (145), and Kolkata Knight Riders (142). Older franchises naturally sit higher on this list because they have played more seasons than newer teams like Gujarat Titans (47) or Lucknow Super Giants (34).

**Scoring trend across seasons** From 2008 to 2022, the average first-innings score stayed mostly between 150.3 (in 2009) and 172.5 (in 2018). Starting in 2023, there is a noticeable jump: the average went up to 182.7 in 2023, 189.6 in 2024, 188.8 in 2025, and reached 193.0 in 2026.

**High-scoring venues** To stop grounds with only a few games from skewing the rankings, I filtered the list to venues that hosted at least 20 matches. The top grounds by average first-innings score are:

* Narendra Modi Stadium, Ahmedabad: 180.7 (53 matches)
* Brabourne Stadium, Mumbai: 178.5 (27 matches)
* Ekana Cricket Stadium, Lucknow: 174.8 (29 matches)
* M Chinnaswamy Stadium, Bengaluru: 174.1 (104 matches)
* Wankhede Stadium, Mumbai: 173.1 (132 matches)

**Toss decision (Bat vs Field)** For the extra question, I checked whether batting or fielding first worked out better after winning the toss across the 1,234 decided matches. Captains chose to field almost twice as often as batting (820 times vs 414 times), and teams that chose to field won 54.4% of their matches compared to 45.4% for teams that chose to bat.

**Limitations** This file only contains match-level totals, so it shows when scores went up and which grounds have higher averages, but it cannot explain the reasons behind those patterns. Also, raw win counts do not adjust for how many seasons each team has played.

## Tools Used

* Python (Google Colab)
* Pandas
* Matplotlib & Seaborn

## Data Credit

Match data reshaped from Cricsheet (https://cricsheet.org), licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).