# IPL Cricket Analytics | Power BI

An end-to-end sports analytics portfolio project exploring Indian Premier League (IPL) match, team and player performance across the 2008–2025 period. The interactive Power BI report contains seven analytical views, from tournament-level summaries to individual match scorecards.

**[View the interactive Power BI report](https://app.powerbi.com/view?r=eyJrIjoiYzc0ZTAyYjUtZTQwNC00ZmY5LWIzNWUtNTA5OTExNTA4NDU1IiwidCI6IjZmZTRkYzkxLWM3NWItNDRjMS1hYThhLWYxNTE2ZGZiOGNiNCJ9)**

## Technical skills demonstrated

- **Power BI & DAX:** KPI measures, conditional calculations, aggregations and performance ratios.
- **Data modelling:** Combining match-level, innings-level and ball-by-ball data to support analysis at different levels of detail.
- **Exploratory analysis:** Historical trends, player rankings, scoring patterns, partnerships and opposition comparisons.
- **Interactive reporting:** Season, team and player filters, page navigation and match-level drill-through.
- **Geospatial analysis:** Azure Maps for venue exploration.

## Dashboard overview

### 1. Season overview

Tournament winners, runners-up, season KPIs and historical playoff performance.

**Finding:** Chennai Super Kings and Mumbai Indians each recorded five championship titles in the historical summary. Chennai defeated Mumbai in the 2010 final.

![Season overview](Cricket_home.png)

### 2. Team performance analysis

Compares team scoring, wickets, leading players, dismissal types, toss outcomes and powerplay versus death-over performance.

**Finding:** For Rajasthan Royals in 2012, Ajinkya Rahane led the displayed batting rankings with 560 runs, followed by Rahul Dravid with 462. Average powerplay scoring was 53 runs versus 49 in the death overs.

![Team analysis](Cricket_Team.png)

### 3. Batting analysis

Explores batting averages, strike rates, scoring distributions, seasonal performance, partnerships and batter-versus-bowler matchups.

**Finding:** Glenn Maxwell's displayed record includes 2,820 runs at a strike rate of 155.12. His highest seasonal run total in the chart was 552 in 2014, followed by 513 in 2021. Caught was his most frequent dismissal type.

![Batting analysis](Cricket_Batsman.png)

### 4. Bowling analysis

Evaluates wickets, economy rates, bowling averages, delivery outcomes, dismissal types and match-level bowling figures.

**Finding:** Sunil Narine recorded seven wickets in eight matches in the selected 2015 view, with an economy of 7.53 and best figures of 4/19. His historical wicket chart peaks at 24 in 2012.

![Bowling analysis](Cricket_Bowler.png)

### 5. Fixtures and results

Enables match selection, result exploration, player-of-the-match reporting and over-by-over cumulative scoring comparisons.

**Finding:** On 9 April 2017, Mumbai Indians successfully chased Kolkata Knight Riders' 178/7, finishing on 180/6 and winning by four wickets.

![Fixtures and results](Cricket_Fixtures.png)

### 6. Venue analysis

Uses Azure Maps to explore match locations alongside scoring, wicket and team-performance indicators.

![Venue analysis](Cricket_Venue.png)

### 7. Match scorecard

Provides granular batting and bowling statistics, dismissal details, boundaries, wickets and economy rates through match-level drill-through.

**Finding:** In the selected match on 24 April 2017, Rising Pune Supergiant defeated Mumbai Indians by three runs. Rohit Sharma scored 58 from 40 balls, while Jaydev Unadkat took three wickets.

![Match scorecard](Cricket_Scorecard.png)

## Data Model

The Power BI solution uses a relational data model consisting
of seven tables, combining match-level data, ball-by-ball
records, player information, team details and season results.

![Power BI Data Model](Data_Model.png)

### Data Modelling Techniques

- One-to-many relationships
- Match-level and delivery-level data integration
- Reference tables for player and team information
- Relationship-based filter propagation
- Centralised DAX measures table
- Disconnected helper table for dynamic scorecard selection

### Analytical Calculations

The dedicated measures table contains DAX calculations
supporting batting averages, strike rates, bowling economy,
wicket analysis, cumulative runs, team performance,
venue statistics and player comparisons.

## Project scope

This independent portfolio project demonstrates how detailed sports data can be transformed into interactive analytical reporting. Findings refer to the displayed report data and filter selections rather than live IPL statistics.
