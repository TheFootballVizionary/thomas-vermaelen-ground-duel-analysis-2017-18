# Thomas Vermaelen — Ground Duel Analysis (2017/18)

An individual defensive duelling profile of Thomas Vermaelen at FC Barcelona using StatsBomb Open Data, Python and mplsoccer.

## Project objective

Spatially analyse Vermaelen's recorded ground contests and distinguish successful defensive challenges from instances where he was dribbled past or committed a defensive foul. The study uses two custom metrics: Ground Duel Success Rate (GDSR) and Bypass Rate (BR%).

![Thomas Vermaelen ground duel profile](Thomas_Vermaelen_Ground_Duel_Profile_2017_18.png)

## Data and scope

- **Competition:** La Liga 2017/18
- **Player:** Thomas Vermaelen, FC Barcelona
- **Source:** [StatsBomb Open Data](https://github.com/statsbomb/open-data)
- **Sample:** Available fixtures only; this is not a complete league-season or league-wide benchmarking study. The original working analysis reported 27 ground duels.

## Methodology

1. Retrieve available season matches and event data with StatsBombPy.
2. Identify the target player's tackles, 50/50 challenges, dribbled-past events and committed fouls.
3. Classify outcomes using the custom framework below. Remove identifiable non-ground and offensive fouls; review ambiguous fouls.
4. Deduplicate exact event IDs and consolidate explicitly related nearby events belonging to the same player. Flag potential duplicate fouls and repeated advantage calls for manual review; unsuccessful outcomes take precedence when a contest is consolidated.
5. Extract event locations on the StatsBomb 120 × 80 pitch. Exclude invalid coordinates from the visualisation only.
6. Calculate GDSR and BR% using all classified, consolidated ground duels, then construct the pitch map and export a 600 DPI PNG.

### Ground duel classification

| Event | Outcome | Classification |
|---|---|---|
| Tackle | Won, Success In Play, Success Out, Lost In Play, Lost Out | Successful |
| 50/50 | Won, Success To Team, Success To Opposition | Successful |
| 50/50 | Lost | Unsuccessful |
| Dribbled Past | All retained events | Unsuccessful |
| Foul Committed | Retained defensive ground-foul proxy | Unsuccessful |

A tackle counts as successful if it legally dispossesses the opponent, regardless of which team obtains subsequent possession. A foul and dribble representing a single contest are consolidated, favouring the dribbled-past event. Aerial contests, pressures and uncontested ball recoveries are excluded.

### Metric definitions

**Ground Duel Success Rate (GDSR):**

`Successful ground duels / Total ground duels × 100`

**Bypass Rate (BR%):**

`Times dribbled past / Total ground duels × 100`

Both denominators include fouls and unsuccessful 50/50 challenges. Higher GDSR and lower BR% are desirable. Fouls are unsuccessful ground duels but are not bypasses unless the same contest is recorded as Dribbled Past.

### Visualisation

| Marker | Event |
|---|---|
| Blaugrana red circle | Successful tackle |
| Filled Blaugrana blue square | Successful 50/50 challenge |
| Unfilled Blaugrana blue square | Unsuccessful 50/50 challenge |
| Barcelona gold cross | Dribbled past |
| Barcelona gold triangle | Defensive foul committed |

The graphic uses a vertical 12 × 8 zoned pitch with a Barcelona-inspired palette. Both rates are displayed in the statistical panel, while their formulas remain in the documentation above. All five marker categories appear in the legend, even if a category has no recorded events.

## Repository structure

| File | Purpose |
|---|---|
| `thomas_vermaelen_ground_duel_analysis_2017_18.ipynb` | Complete analytical notebook |
| `Thomas_Vermaelen_Ground_Duel_Profile_2017_18.png` | High-resolution final graphic |
| `README.md` | Project documentation |
| `requirements.txt` | Python dependencies |

## Reproduce the analysis

Install the dependencies in a Python 3 environment:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open the notebook and execute its cells in order with an internet connection. Review flagged possible duplicates and ambiguous fouls; record confirmed exclusions and duplicate pairs in the notebook's configuration cell and rerun the complete notebook.

The notebook produces the PNG and an optional Excel video verification log containing the fixture, clock, classification, coordinates and source event IDs.

## Limitations

- StatsBomb Open Data covers selected Barcelona fixtures rather than all league matches.
- The GDSR and Bypass Rate are custom event-derived measures, not official StatsBomb aggregate statistics. They cannot capture every physical contest or successfully contained attacker.
- Retained defensive fouls are a proxy; their precise ground/aerial context is not always identifiable.
- Nearby-event deduplication uses explicit links and heuristic review windows; manual confirmation is needed for ambiguous cases.
- The recorded 27-duel working sample is not hard-coded. Changes in data or manual decisions may alter final counts.

## Credits

**Analysis & Visualisation:** The Football Vizionary

**Data:** StatsBomb Open Data. See the [data usage terms](https://github.com/statsbomb/open-data) and [StatsBomb Media Pack](https://statsbomb.com/media-pack/) for attribution requirements when publishing the graphic.
