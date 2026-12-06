# Courtside — NBA & Football Analytics and Predictions

Courtside is a sports analytics web app that predicts **NBA player/team stats** and **football match outcomes** across 10 major club leagues. Instead of asking an AI chatbot to guess scores from scratch, every prediction starts with a real math/statistical model built from actual match and box-score history, and uses AI only to check for breaking news (like injuries or lineup changes) within strict limits.

---

## What It Does

### 🏀 NBA (Players & Teams)
- **Player Stat Projections:** Search any NBA player to see their recent game logs, season averages, next scheduled game (automatically converted to your local time zone), and projected **Points, Assists, Rebounds, 3-Pointers, Steals, and Blocks** with expected low–high ranges.
- **Team Projections:** Browse all 30 NBA teams, view current rosters, and generate team-level score and stat projections for their next matchup.
- **News-Aware AI Check:** Before finalizing a prediction, the backend checks recent news (injuries, minutes restrictions, rest) and can nudge the statistical model's numbers slightly—never inventing numbers on its own.

### ⚽ Football (10 Club Competitions)
Covers **Premier League (`PL`), Champions League (`CL`), La Liga (`PD`), Serie A (`SA`), Bundesliga (`BL1`), Ligue 1 (`FL1`), Eredivisie (`DED`), Primeira Liga (`PPL`), Championship (`ELC`),** and **Brasileirão (`BSA`)**.
- **Predictions Tab (Home):** Displays upcoming fixtures with:
  - **1X2 Win/Draw/Loss probabilities** (Home Win, Draw, Away Win)
  - **Predicted scoreline** aligned with the favored outcome
  - **3 Picks per match** (2 low-risk + 1 high-risk) across Double Chance (`1X`, `12`, `X2`), Both Teams to Score (`GG`, `NG`), and `Over/Under` goal lines
  - Click any match card to open the **Match Analysis** popup (Expected Goals `xG`, confidence, recent form, head-to-head history, and injury notes)
- **Results Tab:** View past finished matches by competition, and click any match for its full breakdown.
- **Top Scorers, Top Assists, Browse & Player Search:** Explore league tables, team squads, and individual player scoring/assist rates.

### Built-In UX Details
- **Live Score Ticker:** Shows recent/live NBA scores when on the NBA tab and Football scores when on the Football tab.
- **Local Time Zones:** Game dates and kickoff/tip-off times automatically adjust to your device's local time zone.
- **Mobile & Device Back Button:** Navigating tabs, teams, players, or match popups updates browser history so pressing Back on your phone or browser goes back one screen instead of closing the app.

---

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, and Radix UI, gated behind **Supabase Auth** (email/password login).
- **Backend:** Python **FastAPI** (`nba_server.py` mounts `football_server.py` so everything runs in one service).
- **Database:** **Supabase (PostgreSQL)** — read via direct Postgres (`db_loader.py` using `DATABASE_URL`) for fast loads, with Supabase REST API fallback.
- **AI Layer:** Google **Gemini** (`gemini_context.py`) with Google Search grounding for injury/news checks.

---

## Running Locally

### 1. Frontend
```bash
npm install
npm run dev
```

### 2. Backend
```bash
pip install -r requirements.txt
uvicorn nba_server:app --reload
```
*(For running only the football API on port `8001` locally, you can also run `uvicorn football_server:app --port 8001 --reload`.)*

---

## Environment Variables

### Backend (`.env`)
| Variable | Purpose |
|---|---|
| `SUPABASE_URL` | Your Supabase project URL |
| `SUPABASE_SERVICE_KEY` | Supabase service role key (for server reads & refresh scripts) |
| `DATABASE_URL` | Direct PostgreSQL connection string (speeds up startup & squad loads) |
| `GEMINI_API` | Google Gemini API key for news/injury refinement (optional; falls back to pure math if missing) |
| `FOOTBALL_API_KEY` | `football-data.org` API key (only needed locally when running `football_refresh.py`) |
| `REFRESH_TOKEN` | Secret token protecting `POST /footballrefresh` cron endpoint |
| `DEPLOYED_BACKEND_URL` | Optional URL of your live backend so local refresh scripts trigger `/reload` automatically |
| `ALLOWED_ORIGINS` | Comma-separated frontend URLs allowed by CORS |

*If `SUPABASE_URL` is not set locally, `nba_server.py` falls back to `nba_player_game_logs.csv`.*

### Frontend (`.env`)
| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Backend API base URL |
| `VITE_FOOTBALL_API_URL` | Optional separate football API URL during local development |
| `VITE_SUPABASE_URL` | Supabase project URL for user login |
| `VITE_SUPABASE_ANON` | Supabase public anon key for user login |

---

## Refreshing Data

The live backend is a **pure reader**—it reads from Supabase and never scrapes live sports sites during user requests. Data is updated using these scripts:

| Script / Endpoint | What It Updates |
|---|---|
| `python nba_refresh.py` | Fetches NBA box scores, player profiles, and rosters from ESPN/NBA and upserts to Supabase, then calls `/reload` |
| `python nba_schedule_refresh.py` | Refreshes the NBA season schedule (`nba_schedule`) with UTC tip-off times |
| `python nba_espn_squads.py` | Refreshes NBA team rosters from ESPN (useful after trades/signings) |
| `python football_refresh.py` | Pulls competitions, teams, matches, standings, and scorers for all 10 leagues from `football-data.org` (~5–9 min with `--skip-squads`, ~25–35 min with squads), then calls `/football/reload` |
| `python football_espn_squads.py` | Backfills full football team squads from ESPN's public API |
| `POST /footballrefresh?skip_squads=true` | Remote cronjob endpoint (requires `X-Refresh-Token` header) to refresh football scores/matches in the background |

---

## Backtesting & Accuracy Reports

Both statistical models have been tested using strict chronological **walk-forward backtests** (only using past games to predict future games—zero future data leakage):
- **NBA Backtest:** [backtest.py](backtest.py) & [backtest_report.md](backtest_report.md)
- **Football Backtest:** [football_backtest.py](football_backtest.py) & [football_backtest_report.md](football_backtest_report.md)
- **Architecture Deep Dive:** [HOW_IT_WORKS.md](HOW_IT_WORKS.md)
- **Pipeline Docs:** [docs/workflow.md](docs/workflow.md) & [docs/refresh.md](docs/refresh.md)
