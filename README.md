# Fantasy Index

A static NFL fantasy-football dashboard ranking quarterbacks, running backs, wide receivers, tight ends, kickers, and team defenses by average fantasy points per game.

## Run locally

Serve the project directory so the page can load its adjacent data file:

```sh
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Data and scoring

The included `data.json` contains 2016–2025 regular-season player stats and team defense totals from [nflverse](https://github.com/nflverse/nflverse-data/releases/tag/stats_player). The page calculates PPG as total points divided by games played over the selected seasons. Half PPR is the midpoint between standard and full-PPR scoring. Team defenses use a conventional scoring model: sacks (1), interceptions/fumble recoveries/blocked kicks (2), defensive or return TDs (6), safeties (2), and points-allowed tiers (0: 10, 1–6: 7, 7–13: 4, 14–20: 1, 21–27: 0, 28–34: −1, 35+: −4). PPR does not affect D/ST scoring; individual defensive players are not included.
