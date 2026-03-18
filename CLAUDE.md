# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Academic data science project analyzing Dota 2 matchmaking systems and their impact on player retention/churn. Research question: *How do algorithmic matchmaking systems (SBMM vs. EOMM) influence player retention behaviors?*

Author: Ludovic Jaccard — HEG Arc, Neuchâtel, Switzerland (3IGPT program).

## Environment

Python virtual environment is at `.venv/`. Activate with:
```bash
source .venv/Scripts/activate  # Windows/bash
```

No requirements file is present — check `.venv/Lib/site-packages/` to discover installed packages.

## Dataset Structure

All CSV files are sourced from the YASP/OpenDota Dota 2 public dataset (~50,000 matches, ~500,000 players):

| File | Description |
|------|-------------|
| `match.csv` | Core match metadata (50K rows): duration, radiant_win, game_mode, cluster, first_blood_time |
| `players.csv` | Per-player per-match performance (500K rows): kills/deaths/assists, gold/XP per min, items |
| `player_ratings.csv` | TrueSkill ratings (834K rows): trueskill_mu, trueskill_sigma, total_wins, total_matches |
| `match_outcomes.csv` | Win/loss per player per match (1.8M rows) |
| `player_time.csv` | Time-series stats within matches (2.2M rows) |
| `purchase_log.csv` | Item purchase events (18M rows): item_id, time, player_slot |
| `ability_upgrades.csv` | Skill upgrade events (8.9M rows) |
| `teamfights.csv` / `teamfights_players.csv` | Team fight events and per-player participation |
| `objectives.csv` | Objective capture events (towers, Roshan, etc.) |
| `chat.csv` | In-game chat messages |
| `test_labels.csv` / `test_player.csv` | Held-out test set for churn/retention prediction |

**Reference tables:** `hero_names.csv`, `item_ids.csv`, `ability_ids.csv`, `cluster_regions.csv`, `patch_dates.csv`

**Raw sample:** `yasp_sample.json` — example YASP API response showing original JSON schema before CSV extraction.

## Key Domain Concepts

- **TrueSkill**: Bayesian skill rating system (mu = skill estimate, sigma = uncertainty); used in `player_ratings.csv`
- **SBMM**: Skill-Based Matchmaking — matches players by skill level
- **EOMM**: Engagement-Optimized Matchmaking — optimizes for retention/engagement metrics
- **Churn**: Players who stop playing; `test_labels.csv` likely encodes churn labels for prediction
- **Player slots 0–4**: Radiant team; slots 128–132: Dire team (Dota 2 convention)
- **Cluster**: Server region identifier; maps to region via `cluster_regions.csv`

## Data Loading Tips

These files are large — use chunked reading or filtering when possible:
```python
import pandas as pd
# Chunked read for large files
for chunk in pd.read_csv('purchase_log.csv', chunksize=500_000):
    ...
# Filter at load time
players = pd.read_csv('players.csv', usecols=['match_id', 'account_id', 'kills', 'deaths', 'assists'])
```

Join key: `match_id` links `match.csv` → `players.csv` → most other tables. `account_id` links player-level tables.
