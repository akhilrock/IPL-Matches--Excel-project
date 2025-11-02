# IPL Matches Analysis Project

## Overview
This project analyzes Indian Premier League (IPL) match data from 2008–2022. It includes results, teams, toss decisions, venues, and key performance statistics. The dashboard visualizes trends such as win modes, toss impacts, and major venues.

## Dataset Details

### Matches.csv
- Rows: 577 | Columns: 19
- Contains match-level details such as results, teams, toss decisions, and match outcomes.

### Teams.csv
- Rows: 13 | Columns: 3
- Maps team IDs to their names and short codes.

## Data Cleaning and Preprocessing
- Normalized Venue_Name, City_Name, and Host_Country using PROPER() and TRIM().
- Converted Match_Date to Excel Date and derived Year and Month.
- Used VLOOKUP/XLOOKUP for mapping team IDs to names and short codes.
- Flagged rows with IS_Result=0 or Win_Type in {Tie, No Result}.

## Data Analysis and Calculations
- **Win Mode Split:** Computed % of wins by chasing vs defending.
- **Toss Impact:** Calculated toss-to-match win conversion rate per team.
- **Largest Wins:** Found top 10 largest win margins by runs and by wickets.
- **Venue & City Stats:** Identified top 10 venues and cities by match count and win mode distribution.

## Conditional Formatting
- Highlighted D/L (Duckworth–Lewis) matches.
- Emphasized big wins (≥50 runs or ≥8 wickets).
- Flagged rows with IS_Result=0 or missing Match_Winner_Id.

## Dashboard
The Excel dashboard (`dashboard/Match_Final_Dashboard.xlsx`) includes:
- Interactive dropdown filters for season and team.
- Charts showing toss vs match wins, win-mode distributions, and venue insights.
- Conditional formatting for quick data interpretation.

## Folder Structure
```
IPL-Matches-Project/
│
├── data/                  # Raw and processed data files
├── analysis/              # Cleaning steps and insights summary
├── dashboard/             # Excel dashboard
├── docs/                  # Problem statement and documentation
└── README.md
```

## Author
**Thakur Akhil Singh**
