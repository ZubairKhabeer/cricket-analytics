# Selected DAX Measures

Representative measures from the IPL Power BI model (93 measures in the original export). Original expressions and names are retained; these are examples, not a standalone executable script. All selected measures are marked Valid in the export, which does not establish numerical correctness.

## Implementation examples

### winner
Returns the selected season winner.
```dax
winner =
SELECTEDVALUE(Season_Win[Winner])
```

### Winner Logo
Looks up the winning team logo using the selected winner.
```dax
Winner Logo =
VAR Team_Name =
    [winner]
RETURN
    LOOKUPVALUE(
        teams[image_url],
        teams[team_name], Team_Name
    )
```

### Fifties
Aggregates runs by match and batter, then counts scores from 50 to 99.
```dax
Fifties =
VAR BatterScores =
    SUMMARIZE(
        ball_by_ball,
        ball_by_ball[match_id],
        ball_by_ball[batter],
        "RunsScored",
            SUM(ball_by_ball[batter_runs])
    )
RETURN
    COUNTROWS(
        FILTER(
            BatterScores,
            [RunsScored] >= 50
                && [RunsScored] < 100
        )
    )
```

### Hundreds
Counts match-level batter totals of at least 100.
```dax
Hundreds =
VAR BatterScores =
    SUMMARIZE(
        ball_by_ball,
        ball_by_ball[match_id],
        ball_by_ball[batter],
        "RunsScored",
            SUM(ball_by_ball[batter_runs])
    )
RETURN
    COUNTROWS(
        FILTER(
            BatterScores,
            [RunsScored] >= 100
            )
    )
```

### Matches Played
Uses selected team and season, virtual filtering and both team columns; restricts results to blank New Stage.
```dax
Matches Played =
VAR TeamName =
    SELECTEDVALUE(teams[team_name])
VAR SelectedYear =
    SELECTEDVALUE(Season_Win[Year])
RETURN
    CALCULATE(
        COUNTROWS(ipl_matches),
        REMOVEFILTERS(ipl_matches),
        TREATAS(
            {SelectedYear},
            ipl_matches[season_id]
        ),
        FILTER(
            ALL(ipl_matches),
            (ipl_matches[team1] = TeamName
                || ipl_matches[team2] = TeamName)
                && ipl_matches[New Stage] = BLANK()
        )
    )
```

### Won
Counts wins for the selected team and season with blank New Stage.
```dax
Won =
VAR TeamName =
    SELECTEDVALUE(teams[team_name])
VAR SelectedYear =
    SELECTEDVALUE(Season_Win[Year])
RETURN
    CALCULATE(
        COUNTROWS(ipl_matches),
        REMOVEFILTERS(ipl_matches),
        TREATAS(
            {SelectedYear},
            ipl_matches[season_id]
        ),
           ipl_matches[match_winner] = TeamName,
           ipl_matches[New Stage] = BLANK()
        
    )
```

### Top 3 Scorers
Builds a virtual player summary, ranks by runs and formats the top three as text.
```dax
Top 3 Scorers =
VAR BatterStats =
    ADDCOLUMNS(
        VALUES(ball_by_ball[batter]),
        "TotalRuns",
            CALCULATE(
                SUM(ball_by_ball[batter_runs])
            )
        
    )

VAR TopBatters =
    TOPN(
        3,
        BatterStats,
        [TotalRuns], DESC,
        ball_by_ball[batter], ASC
    )

RETURN
    CONCATENATEX(
        TopBatters,
        ball_by_ball[batter]
            
            & " - "
            & FORMAT([TotalRuns], "#,##0")
            & " Runs",
        UNICHAR(10),
        [TotalRuns], DESC
    )
```

### Selected Match Winner
Transfers selected match IDs from delivery records to match records.
```dax
Selected Match Winner =
VAR SelectedMatchIDs =
    CALCULATETABLE(
        VALUES(ball_by_ball[match_id])
    )
RETURN
    CALCULATE(
        SELECTEDVALUE(ipl_matches[match_winner]),
        TREATAS(
            SelectedMatchIDs,
            ipl_matches[match_id]
        )
    )
```

### Cumulative Runs by Team
Uses a disconnected team selector and cumulative over filter to calculate run progression.
```dax
Cumulative Runs by Team =
VAR CurrentTeam =
    SELECTEDVALUE('Scorecard Teams'[Team])
VAR CurrentOver =
    MAX(ball_by_ball[over_number])
RETURN
    CALCULATE(
        SUM(ball_by_ball[total_runs]),
        REMOVEFILTERS(ball_by_ball[team_batting]),
        TREATAS(
            {CurrentTeam},
            ball_by_ball[team_batting]
        ),
        FILTER(
            ALLSELECTED(ball_by_ball[over_number]),
            ball_by_ball[over_number] <= CurrentOver
        )
    )
```

### players_no_mat
Counts distinct match IDs in the current context.
```dax
players_no_mat =
DISTINCTCOUNT(ball_by_ball[match_id])
```

### player_top_score
Finds the maximum match-level batter total.
```dax
player_top_score =
MAXX(
    SUMMARIZE(
        ball_by_ball,
        ball_by_ball[batter],
       ball_by_ball[match_id],
        "topscore",
            SUM(ball_by_ball[batter_runs])
    ),
    [topscore]

)
```

### play_Bow_Wic
Excludes specified dismissal types not credited to the bowler.
```dax
play_Bow_Wic =
CALCULATE(
    SUM(ball_by_ball[Wicket_Flag]),
    NOT(
        ball_by_ball[wicket_kind]
            IN {
                "run out",
                "retired hurt",
                "retired out",
                "obstructing the field"
            }
    )
)
```

### Total Deliveries
Counts delivery records in the current context.
```dax
Total Deliveries =
COUNTROWS(ball_by_ball)
```

### Total Sixes
Counts records with six batter runs.
```dax
Total Sixes =
CALCULATE(
    COUNTROWS(ball_by_ball),
    FILTER(
        ball_by_ball,
        ball_by_ball[batter_runs] = 6
    )
)
```

## Validation considerations
- Match counts and wins use a single selected season and team; test multi-select and unfiltered states.
- Match-level batting aggregates should be checked for super-over or multiple-innings records.
- Venue rankings depend on the report filter context.
- Wicket attribution depends on the accuracy of the source wicket flag and dismissal categories.
- Boundary counts assume batter-run values correspond to boundaries.