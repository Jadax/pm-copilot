# PM Copilot

A private match advisor and autopilot for [Planetarium Manager](https://www.pmanager.org) — delivered as a licensed Tampermonkey userscript.

> **Access is by invitation / license only.** This page is the public showcase. The source code and engine are not published here.

## What it does

PM Copilot adds a slim panel to every page of the game and prepares each match for you:

| Tab | What you get |
|---|---|
| **Match** | Best formation, XI, style and passing across ~1000 combinations; the opponent's real engine zone ratings from recent match reports, usual shapes, tired players and confirmed advanced tactics; every advanced tactic judged against the in-game rules; attitude (Normal / Match of the Season / Play it Cool), captain, penalty taker and alternatives. |
| **Squad** | Ratings, fitness, the game's own Affected Quality (form, experience, happiness, fitness), projected rating at 26, contract years; who is just outside the XI and why. |
| **Training** | The best individual order per player and the staff skill, for the main squad, reserves and youth team. |
| **Club** | Finances against the wage roof, staff Hire / Keep / Skip from live wages, stadium, academy and sponsor advice. |
| **Scout** | Any transfer search ranked for your team — best buys, best value, prospects, squad depth and a squad plan toward a target Quality — with Buy / Develop / Skip badges in the game's own table. |
| **Auto** | Autopilot switches, activity log, health checks and **What I've learned**. |

The **autopilot** keeps the next match prepared on any page: match orders and later fixtures, match events, the best-expected-value lecture, training, renewals of keepers at their minimum asked wage within the wage roof, youth-team moves and the academy speciality once a season. Bids, purchases, staff hires and facility builds stay advice only.

## How it learns

Everything runs locally in your browser:

1. **Match database** — once a day it reads every match report in your division: both teams' engine zone ratings, formations, styles, advanced tactics, weather and score.
2. **Self-calibration** — it refits its match model on that database (Poisson likelihood over a grid, averaged by likelihood so the pick is smooth) and its training-growth rates from your players' exact per-session gains.
3. **Graded forecasts** — before each match it records the plan and the forecast; afterwards it grades the forecast against the result and against the pundits. See **Auto → What I've learned**.

## The model, briefly

- **Ratings**: weighted position skills (main ×2 secondary, small physical weight) × position/side fit × the game's Affected Quality, converted to engine "stars".
- **Opponent**: their skills are hidden, so it uses the engine's own zone ratings from their recent matches, their usual shape, quality grades and anything your scout has observed.
- **Goals**: lane-by-lane attack vs defence, keeper, midfield and passing style → expected goals → win/draw/loss. Shown odds lean 25% on the pundits.
- **Player value**: growth by potential grade, −25%/year from 21, skill loss from 27; compared at 26 and over five seasons so a 17- and a 24-year-old are judged fairly.

## Screenshots

_(add 2–4 screenshots here)_

## Getting access

PM Copilot is distributed privately as a licensed userscript with a personal install link and automatic updates.

- Contact: reach **Tushant Sharma** via [Astraiva](https://astraiva.app/) or open an issue on this repository to request access.
- A license key gives you a personal install link and keeps your copy up to date.

Please do not share your install link or license key — keys are personal and can be revoked.

---

Part of the [Astraiva](https://astraiva.app/) catalogue.
