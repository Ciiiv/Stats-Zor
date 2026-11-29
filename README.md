# Stats-Zor

NHL player analysis that runs entirely in the browser. Search any skater or goalie, compare two players, and follow them from a single season to their whole career.

**Live site:** https://ciiiv.github.io/Stats-Zor/
**How it works:** https://ciiiv.github.io/Stats-Zor/about.html explains the math, logic and limits behind every section.
**Executive overview:** [docs/OVERVIEW.md](docs/OVERVIEW.md) is a short, high-level summary of each section, the models and the code. [docs/BUILD.md](docs/BUILD.md) walks through the build: script order, inputs, outputs, and which page reads which file. [docs/CHECKS.md](docs/CHECKS.md) records the checks the site is tested against (missing games, value vs. real standings, data matches) and what each found.

## What's on the site

The player page (`index.html`) opens with two profile cards (season line, scores, trophies, and NHL EDGE tools like skating speed and shot speed with a slowing-down flag), then four parts, matching the nav bar:

1. **How he played:** one season, MoneyPuck data.
   - **Two-way composite:** ranking with adjustable defense, offense and role weights.
   - **Stat board:** a color-coded percentile matrix, filled with top-ranked or most-similar players.
   - **Head to head:** percentile radar plus a side-by-side table.
   - **Shot environment:** xGF/60 vs. xGA/60, and zone starts vs. relative impact.
   - **Small-sample projections:** `SKATER_GAMES_FULL` (150) in `scripts/build_value.py`: a skater projection built on fewer games over its 3-season window is pulled toward an average regular at the position. Projections in `value.json` that were pulled carry `raw_war82`, `prior` and `games`.
- **Isolated impact:** each skater's own effect on 5v5 chances for and against, from a regression over every shift (2010-11 on), next to the relative number, for one season or three, plus a test of which predicts next season better.
   - **Shot maps:** where he shoots compared with his position, and finishing by location, smoothed (default) or in raw cells.
   - **Linemates and partners:** 5v5 results with and without each teammate.
   - **Team swap:** projects his on/off impact onto another team.
2. **How he's used:** game-by-game deployment.
   - **Role and fit:** who he played against and with at 5v5 (share of time against top lines and top pairs, and the isolated impact of opponents and linemates, from shift charts), then line or pair, PP and PK units, and zone starts each night. Results are judged three ways (5v5 results, overall value, against his role), with a note on what the data can't see.
   - **Team deployment card:** every regular on a team, "used as" vs. 5v5 fit, overall fit and vs. role, with flags.
3. **What he's worth:** the Stats-Zor value model.
   - **Value and worth:** wins above replacement by component, priced with the salary cap; worth for this season and over the last three; a read-only "5v5 method" breakdown (relative only, isolated only, the blend used); an optional cap-hit box for the underpaid/overpaid comparison.
   - **Fair-value contract:** the AAV his projected value justifies for 1–7 year terms.
4. **Vs. history:** careers back to 1917-18.
   - **Career vs. career:** era-adjusted totals, same-age and same-stage comparisons, trophies and Cups.
   - **Career arcs and comps:** every season by age, plus the closest historical comps.

Both player pages have a **scouting lists** sidebar (right side on wide screens, a tap-to-open line on phones). Skaters get eleven tabs: **Unsung** (elite isolated impact the points don't show; the site's original idea), **Carrying the load** (scoring while carrying a weak team), **Shutdown** (elite isolated defense against real competition), **Breakout watch** (24 and under, isolated impact jumped), **Due for a bounce** (proven finishers well below expected) **Big minutes, low impact**, then **Faceoffs**, **Special teams**, **Puck play**, **Discipline** and **Leaders** (plain five-on-five leaderboards, best and worst: xG share, own expected goals, expected goals against, forward lines and D pairs; this season with a growing minimum, or three seasons). Goalies get seven tabs: **Little help**, **Stealing games**, **Danger specialist** (high-danger shots, three seasons), **Breakout goalie**, **Due for a bounce**, **Heavy workload, below average** and **Leaders** (goals saved above expected, all shots and high-danger), each with shot minimums (1,000+ shots this season, scaled; 2,500+ for three-season judgments). Lists built on three-season isolated impact need 1,500+ five-on-five minutes. Top 10 with show more; click a name to open his page.

The goalie page (`goalies.html`) has the same four parts, built for goalies. Searching a goalie on the skater page sends you there, and the other way around.

1. **How he played:** goalie composite (stopping, danger and situations, workload), stat board, head to head, shot environment (how much help he got), maps of the shots he faced, and a goalie swap.
2. **How he's used:** start share and role, rest and back-to-back splits, quality starts, form through the season, and a team goalie card with results fit.
3. **What he's worth:** goals saved above a replacement goalie, priced with the goalie share of the cap, plus a fair-value contract.
4. **Vs. history:** careers back to 1917-18, with save % against the league average (1955-56 on), goals saved above average and era-adjusted GAA.

Two more pages:
- **Trade machine** (`trade.html`): two teams picked in the header, with a live score next to them; skaters and goalies (including players under team control who aren't on the active roster, like ones sitting out), prospects and draft picks; years left on each contract and optional cap hits (you enter both); restricted-free-agent seasons estimated from age and NHL games (a checkbox you can override); prospects with 40+ NHL games blend their own record with their draft slot; wins and surplus verdicts side by side; optional team plans (No preference, Contending, Bubble team, Rebuilding) that weigh wins by when they arrive.
- **Teams** (`teams.html`): one team and season at a time. A card with the 5v5 expected-goal share and rank, the recent trend and the head coach(es); a rolling 10- or 20-game 5v5 trend line (coaching changes marked); a game-by-game lineup strip (each player's line or pair by that night's ice time, or his power-play unit); and the deployment table from the skater page with a "Last 10" column showing recent moves up or down (description only, never used in value). Below that: who carries the team (wins above replacement by age, with a pay-vs-value table for cap hits typed on that page only, cleared on refresh), goalie usage (who started each game), and season-by-season history since 2008-09 (5v5 share, rank, coaches, most valuable player; a button fills in "used about right" for every season, about 30 MB).
- **How it works** (`about.html`): a glossary plus the method for every section.

## How the data works

Nothing runs on a server. `.github/workflows/update-data.yml` is scheduled every morning at 12:17 UTC (about 7 a.m. Eastern), after MoneyPuck's overnight update. It runs nine scripts on GitHub's servers, then commits the JSON files they write to `data/`, and GitHub Pages republishes the site. The site reads those files. GitHub doesn't guarantee start times for scheduled jobs: when its servers are busy the run can start hours late (in late November 2026 it often started mid-afternoon Eastern instead of 7 a.m.). Nothing is lost; the data still updates once a day, and the Monday health check flags a day that's actually missed. Nothing in the pipeline, the site or the scheduled check-ins runs on the owner's computer or needs a browser extension; the only thing kept on a device is cap hits typed into a player page, saved in that browser.

| Script | Writes | From |
|---|---|---|
| `scripts/build_data.py` | `seasons/`, `lines/`, `careers.json`, `mp_careers.json`, `index.json` | MoneyPuck season summaries and lines; NHL stats API (careers, bios, league scoring) and player API (trophies) |
| `scripts/build_shots.py` | `shots/`, `goalies/shots/` | MoneyPuck shot data (shots taken by skaters, shots faced by goalies) |
| `scripts/build_box.py` | `box/` | NHL stats API (summary, scoring per game, realtime, shootout and faceoff-by-zone reports) |
| `scripts/build_disc.py` | `disc/` | NHL stats API penalties report; NHL game-center play-by-play (penalty types: fights, instigators, roughing, non-scrum minors drawn and taken; 1,500 games a run, newest season first) |
| `scripts/build_usage.py` | `usage/`, `teams/`, `teams/coaches/`, `teams/history.json`, `puck/` (arena-adjusted takeaways, giveaways, hits, blocks), `streaks/` (hat tricks, multi-point games, point and goal streaks; `career.json` since 2008-09) | MoneyPuck game-by-game skater data; NHL game-center data for head coaches (`--coach-budget`, 1,500 games a run, newest season first) |
| `scripts/build_edge.py` | `edge/` | NHL EDGE API, one request per player per season (2021-22 on) |
| `scripts/build_goalies.py` | `goalies/seasons/`, `goalies/games/`, `goalies/careers.json`, `goalies/mp_careers.json`; adds goalies to `index.json` | MoneyPuck goalie season and game-by-game files; NHL goalie reports (seasons, game logs, careers) and player API (trophies) |
| `scripts/build_impact.py` | `impact/{season}.json` (isolated 5v5 impact on expected goals, goals and shot attempts, one season and three; isolated power-play and penalty-kill impact; competition and linemate quality in `comp`), `impact/test.json`, `prior_test.json`, `pp_test.json` (the tests behind the settings), `impact/test.json` (forecast test) | NHL shift charts and play-by-play (2010-11 on), MoneyPuck shot data |
| `scripts/build_value.py` | `value.json` (skaters and goalies), `rosters.json` (with jersey numbers), `prospects.json` | The files above, plus NHL roster and draft API |

| Source | Used for |
|---|---|
| [MoneyPuck.com](https://moneypuck.com/data.htm) (2008-09 on) | Expected goals, on/off-ice impact, zone starts, lines and pairs, shots, game-by-game deployment, goalie goals saved above expected |
| NHL stats API (`api.nhle.com`) | Every NHL skater and goalie season since 1917-18, bios, league scoring and save % for era adjustment, goalie game logs (starts, decisions) |
| NHL player API (`api-web.nhle.com`) | Trophies, Stanley Cups, Hall of Fame, current rosters, draft picks |
| NHL shift charts (`api.nhle.com/stats/rest/en/shiftcharts`) and play-by-play (`api-web.nhle.com/v1/gamecenter`) | Who was on the ice for every second of 5v5, faceoff zones and the score, for isolated impact (2010-11 on) |
| NHL EDGE API (`api-web.nhle.com/v1/edge`) | Skating speed, bursts, distance, shot speed, zone time (2021-22 on) |

MoneyPuck data is free for non-commercial use with credit to MoneyPuck.com. Contract data is not included. PuckPedia's terms don't allow scraping, so cap hits are typed in by the user and stay in their browser.

### Model assumptions in code
- **Era adjustment:** `adjusted = actual × 6.0 ÷ that season's league goals per game`.
- **Salary cap and minimum salary by season:** the `CAP` and `MIN` tables at the top of `scripts/build_value.py`. Published caps run through 2027-28 ($113.5M); the model assumes 5% a year after that. Update these when the league announces new figures.
- **Value weights, replacement level, age curves:** also in `scripts/build_value.py`. The skater age curve is fitted from the data each run (`fit_age_curve`, bands in `AGE_BANDS`, at least `AGE_MIN_N` players a band; written to `value.json` as `age_curve`); the hand-set `AGE_MULT` is only a fallback. Goalies use `GOALIE_WEIGHT` (half credit for goals saved, projections) and `GOALIE_WEIGHT_SEASON` (0.6, season value), `GOALIE_SHOTS_K` (projections keep shots ÷ (shots + 3,000) of a goalie's edge over average, and use his own workload), `AGE_MULT_G` and the goalie cap share (1 − `SKATER_SHARE`).
- **Finishing:** season value counts actual finishing (goals minus expected goals). Projections use `FIN_K` in `scripts/build_value.py` (400 forwards, 2,000 defensemen): finishing credit = three-season goals above expected per shot × shots ÷ (shots + K) × this season's shots. Tested against the old half weight and against real standings (Nov 2026, docs/CHECKS.md).
- **Season value vs. projections:** `value.json` season rows hold season value (`war`, `worth`, priced at `per_win`); `fin_credit` and `war_proj` keep the projection basis, and each season's `per_win_proj` is the price the projections and trade machine use.
- **Isolated impact starting points and special teams:** `PRIOR_KEEP` (0.75: each one-season fit starts from 75% of the player's last season), `PRIOR_SPM` (box-score start for players with no usable last season) and `LAMBDA_PP` (80, the 5-on-4 fit) at the top of `scripts/build_impact.py`, chosen by `--prior-test` and `--pp-test` (results in `data/impact/prior_test.json`, `pp_test.json`). `ISO_WEIGHT_PP` (0.5) and `ISO_WEIGHT_PK` (0) in `scripts/build_value.py` set how much isolated special-teams impact the value model uses.
- **Isolated impact:** `LAMBDA` (how hard the regression pulls players toward average; chosen by a held-out-games test) and `FIRST` at the top of `scripts/build_impact.py`. Raw games are kept in the Actions cache (`.cache/impact`, not committed), so a finished season is fetched once; missing past seasons are backfilled `MAX_BACKFILL` a night. `ISO_WEIGHT` in `scripts/build_value.py` is the isolated share of the value model's 5v5 rates, set from `data/impact/test.json`.
- **Pick and prospect values, team control:** `pickWins`, `FUTURE_DISCOUNT`, `PROSPECT_DECAY`, `NHL_BLEND_MIN`, `UFA_AGE` and `UFA_ACC` in `trade.js`. Birth dates and accrued seasons (40+ NHL games, 25+ for goalies) are added to each projection in `value.json` by `build_value.py`.

## Running the update yourself

- **Nightly:** runs on its own, and picks up each new season (from September 1) as soon as MoneyPuck and the NHL publish it. GitHub switches off scheduled jobs in a repo with 60 days of no activity, which can happen over the summer when there's no new data to commit, so each September check the Actions tab and click **Enable workflow** if it's been paused.
- **Each year:** when the league announces a new salary cap, update the `CAP` and `MIN` tables in `scripts/build_value.py`.
- **On demand:** Actions tab → **Update data** → **Run workflow**.
- **Full rebuild:** tick **full** when you run it. This re-downloads every season and takes about 1–2 hours, mostly the game-by-game and shot files. Normal runs only refresh the current season and fill in anything missing.
- **Locally:** run the seven scripts in order: `python scripts/build_data.py`, then `build_shots.py`, `build_usage.py`, `build_edge.py`, `build_goalies.py`, `build_impact.py` and `build_value.py`. Add `--full` to the first six to rebuild everything (`build_impact.py --full` refetches every game since 2010-11, about 30 minutes). They use only the Python standard library.

## Files

```
CLAUDE.md                          working notes for Claude sessions (rules, conventions, testing)
index.html  app.js                 skater page
goalies.html  goalies.js           goalie page
common.js                          shared helpers (formatting, charts, search)
theme.js                           light/dark toggle in the header (auto follows the device)
favicon.svg  favicon-32.png  apple-touch-icon.png   site icon (face-off dot on the blue line); PNGs are rendered from the SVG
trade.html  trade.js               trade machine
teams.html  teams.js               teams page (loads app.js for the deployment fit, without its init)
about.html                         how it works (methods and glossary)
styles.css                         shared styles
scripts/build_data.py              seasons, lines, careers, index
scripts/build_shots.py             shot maps
scripts/build_box.py               box-score detail and faceoffs by zone (descriptive)
scripts/build_disc.py              penalties drawn and taken, fights, instigators, misconducts
scripts/build_usage.py             deployment (roles, splits), team game-by-game lineups, head coaches
scripts/build_edge.py              NHL EDGE tracking
scripts/build_goalies.py           goalie seasons, games, careers
scripts/build_impact.py            isolated 5v5 impact (shift-by-shift regression) and its forecast test
scripts/build_value.py             value model, rosters, prospects
.github/workflows/update-data.yml  nightly job
data/                              generated by the job; don't edit by hand
```

## Updating the site code

The HTML pages load `styles.css?v=…`, `theme.js?v=…`, `common.js?v=…`, `app.js?v=…`, `goalies.js?v=…` and `trade.js?v=…`. Bump the `v` value in every page that loads a file you changed, so browsers fetch the new version instead of a cached one. The nightly data job doesn't need this, because data files are fetched fresh every time.

If you change how a number is calculated, update its entry in `about.html` too.
