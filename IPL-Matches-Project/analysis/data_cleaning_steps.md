# Data Cleaning and Preprocessing Steps (IPL Matches)

1. Normalized text fields (Venue_Name, City_Name, Host_Country) using PROPER() and TRIM().
2. Standardized Match_Date to Excel date and derived Year, Month.
3. Used VLOOKUP/XLOOKUP to map team IDs to names and abbreviations:
   - Team_Name_Id → Team_Name, Team_Short_Code
   - Opponent_Team_Id → Opponent_Team_Name
   - Toss_Winner_Id → Toss_Winner_Name
   - Match_Winner_Id → Match_Winner_Name
4. Flagged rows with IS_Result=0 or Win_Type ∈ {Tie, No Result} as non-standard outcomes.
