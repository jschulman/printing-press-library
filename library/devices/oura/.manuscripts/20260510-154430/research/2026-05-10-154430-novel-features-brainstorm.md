# Oura — Novel Features Brainstorm (subagent audit trail)

> Spawned by Phase 1.5 Step 1.5c.5. Full subagent transcript preserved per
> the novel-features-subagent reference's audit-trail rule. The transcendence
> rows from `### Survivors` are propagated into the absorb manifest; the
> Customer model and Killed candidates do NOT go into the manifest but live
> here for retro/dogfood debugging.

## Customer model

**Persona 1 — Jay (the QS operator / writer-data-skeptic)**

*Today (without this CLI):* He has the Oura app on his phone, a browser tab open to cloud.ouraring.com for the weekly Trends view, and a `~/Downloads` directory full of one-off CSVs he exported once and never re-ran. When he wants to write about a body-temperature spike or HRV crash for a Plan-for-Thursday chapter or a LinkedIn post, he screenshots the app. There is no terminal command that gives him "the last 14 days of readiness scores joined to my workouts" as JSON. He can't answer "how does my readiness change after travel days?" or "what's my worst 5 nights this quarter and why?" without manually scrolling.

*Weekly ritual:* Sunday review — opens the app, eyeballs the week's sleep score line, notes anything weird (low HRV, fever spike, bad night), then forgets it by Tuesday because nothing was written down. Occasionally exports a CSV when a doctor asks.

*Frustration:* The data is his, but it's trapped in someone else's UI. He can't run a SQL query against six months of his own sleep. Every wrapper he's tried is a thin endpoint mirror; nothing compounds.

**Persona 2 — Dr. Mira (the sleep clinician / coach handoff)**

*Today (without this CLI):* A client sends her a one-month screenshot from the Oura app, or — if they're savvy — Oura's built-in Shareable Report which is locked to a fixed timeframe she didn't choose. She wants "April 1 through last Tuesday, readiness + sleep stages + tags they entered for caffeine and alcohol, in a CSV she can paste into her chart prep." She maintains a Notion doc per client and currently retypes numbers off screenshots.

*Weekly ritual:* Reviews 4-6 clients on Sunday evening before Monday sessions. Pulls each client's recent data, looks for patterns ("worse sleep on alcohol days?"), prepares 2-3 talking points per session.

*Frustration:* No way to get a custom-window, tag-conditioned export. Oura's Trends UI doesn't let her filter "readiness on days the client tagged 'alcohol'" — that's exactly the question a coach lives on.

**Persona 3 — Sam (the agent-builder / quantified-self forum lurker)**

*Today (without this CLI):* Builds Claude/agent workflows that need "current sleep context" for the model. Has tried three MCP servers; all of them re-fetch live, none persist, all break on `next_token` past two pages. Wires together hedgertronic's Python SDK in a cron job that dumps JSON to disk, then writes glue code to compare last-7-days-vs-baseline. The glue code is brittle and gets re-written every quarter.

*Weekly ritual:* Tunes the agent prompt that pulls Oura context for a morning briefing. Diffs this week against the rolling 90d window manually in a Jupyter notebook.

*Frustration:* No tool gives him window-compare or correlation as a first-class command. Every agent has to re-invent rolling stats. And he wants alerts ("ping me when 3-day-rolling readiness drops below 70") without standing up Grafana — but every existing tool punts to the dashboard lane.

## Candidates (pre-cut)

| # | Name | Command | Description | Persona | Source | Inline verdict |
|---|------|---------|-------------|---------|--------|----------------|
| C1 | Window compare | `oura compare <metric> --window 14d --baseline 90d` | Diff a rolling window vs a baseline window for any daily metric; output delta, % change, z-score | Jay, Sam | (b) HRV Balance pattern, brief workflow #2 | KEEP — pure local SQL over synced data, mechanical, no LLM |
| C2 | Correlation matrix | `oura correlate [--metrics a,b,...] [--top-k 5]` | N×N Pearson/Spearman correlation across daily metrics, or top-K strongest pairs | Sam, Jay | (b) brief workflow #3, Oura-on-Web gap | KEEP — math, deterministic, joinable in SQL |
| C3 | Tag-conditioned cohort | `oura where-tag "alcohol" --metric readiness --baseline 30d` | "Readiness on days I tagged X" vs baseline; works with enhanced_tag types and free-text tags | Mira, Jay | (b) brief workflow #4, Oura app gap | KEEP — join enhanced_tag on day, group-by, t-test |
| C4 | Best/worst nights | `oura top sleep --bottom 5 --since 90d --explain` | Top/bottom N nights by score with contributor breakdown (latency, efficiency, restfulness, HRV, temp) | Jay, Mira | (b) brief workflow #5 | KEEP — local SQL ORDER BY + per-contributor display |
| C5 | Doctor/coach report | `oura report --start 2026-04-01 --end 2026-05-09 --format pdf\|csv --tags` | Custom-window export combining daily summaries + workouts + tags; ready to hand to a clinician | Mira | (a) Mira's frustration, brief workflow #6 | KEEP — pure assembly from local store, no LLM |
| C6 | Threshold alert | `oura alert "readiness<70 for 3d" [--watch] [--cron]` | Detect trend breaches across daily metrics; one-shot or `--watch` poll mode; emit non-zero exit + JSON event | Sam, Jay | (a) Sam's frustration, brief workflow #7 | KEEP — descope from monitor app to one-shot/poll command |
| C7 | Rolling stats | `oura roll <metric> --window 7d` | Rolling mean/median/stddev for any daily metric over chosen window | Sam | (b) HRV Balance / Trends pattern | KEEP — local SQL window function |
| C8 | Streak | `oura streak <metric> --above 80` / `--below 70` | Longest current/historical streak meeting a condition | Jay | (b) brief priority #3 mentions `streak` | KILLED in Pass 3 — no honest weekly use case |
| C9 | Calendar/CSV join | `oura joincal <file.csv> --on day --metric readiness` | Join an external day-keyed CSV (travel days, meds, workouts elsewhere) to Oura data for cohort analysis | Mira, Jay | (c) cross-source join | KEEP — external file is a CSV the user provides; no third-party API |
| C10 | Sub-daily HRV deep-dive | `oura hrv-night <date> [--window 1h] [--export csv]` | Pull the night's IBI samples for one date, compute rolling RMSSD per window, output to CSV/JSON | Sam, Jay | (b) sub-daily asymmetry, brief workflow #8 | KEEP — uses `interbeat_interval` endpoint, deterministic math |
| C11 | Body-temp deviation early-warning | `oura temp-watch --threshold 0.5 --since 30d` | Surface days where body-temp deviation exceeded threshold | Jay | (b) body-temp deviation as illness signal | REFRAMED — folded into C6 as preset |
| C12 | "How am I trending" briefing | `oura brief [--days 7]` | One-screen text summary: readiness/sleep/activity 7d means vs 90d baselines + tag highlights | Sam | (a) Sam's agent-briefing need | KEEP — pure aggregation, pipe-friendly, no LLM (numbers, not prose) |
| C13 | Anomaly detector | `oura anomaly <metric> --z 2` | Surface days where a metric is >Nσ from rolling baseline | Jay | (b) extends C1 | REFRAMED — folded into C1 as `--anomalies` flag |
| C14 | Sleep-stage decomposition compare | `oura stages compare --window 14d --baseline 90d` | Compare REM/deep/light/awake minutes window-vs-baseline | Mira | (b) `sleep` resource detail | REFRAMED — covered by C1's any-metric design |
| C15 | Tag co-occurrence | `oura tag-affinity --metric sleep_score --top 10` | Which tags most correlate (positive/negative) with a target metric | Mira, Jay | (b)(c) join enhanced_tag + daily | KEEP — strong domain-fit; tag system is uniquely Oura's |
| C16 | "Explain this night" | `oura explain <date>` | One night's full contributor breakdown + same-day tags + workout + body-temp delta, all on one screen | Mira, Jay | (b)(c) cross-resource join | KEEP — presentational but uniquely cross-resource |

## Survivors and kills

### Survivors

| # | Feature | Command | Score | How It Works | Persona | Evidence |
|---|---------|---------|-------|--------------|---------|----------|
| 1 | Window compare | `oura compare <metric> --window 14d --baseline 90d [--anomalies]` | 10/10 | Local SQLite rolling-window aggregate over `daily_*` tables; computes window mean, baseline mean, delta, % change, z-score; `--anomalies` surfaces >2σ days | Jay, Sam | Brief workflow #2 (window comparison), HRV Balance pattern in Oura's own product, no existing wrapper offers it generalized |
| 2 | Correlation matrix | `oura correlate [--metrics a,b,...] [--top-k 5]` | 10/10 | Local Pearson/Spearman across joined `daily_*` tables on `day`; emits matrix or top-K pairs with `r`, `n`, `p` | Sam | Brief workflow #3 explicitly calls out "no tool offers full correlation matrix"; Oura Web only does pairwise |
| 3 | Tag-conditioned cohort | `oura where-tag "<tag>" --metric <m> --baseline 30d` | 10/10 | Joins `enhanced_tag` to `daily_*` on `start_time::date`; splits days into tagged/untagged and emits per-cohort stats + Welch's t | Mira, Jay | Brief workflow #4 ("readiness on alcohol days") — Oura app cannot do this; tag system is unique to Oura |
| 4 | Doctor/coach report | `oura report --start <d> --end <d> --format csv\|md\|pdf --tags` | 10/10 | Assembles daily summaries + workouts + sessions + enhanced_tag in chosen window from local store; renders CSV (always), markdown (always), PDF (stretch) | Mira | Brief workflow #6; Oura's Shareable Reports lock the timeframe — explicit competitor gap |
| 5 | Threshold alert | `oura alert "<expr>" [--watch <interval>] [--json]` | 10/10 | Parses simple expressions (`readiness<70 for 3d`, `temp_deviation>0.5`); evaluates against local store; non-zero exit + JSON event when fired; presets for temp-watch and HRV-crash | Sam, Jay | Brief workflow #7; Sam's explicit frustration ("alerts without standing up Grafana") |
| 6 | Best/worst nights | `oura top sleep --bottom 5 --since 90d --explain` | 9/10 | ORDER BY on `daily_sleep` joined to `sleep` for stage breakdown; per-row contributor expansion | Jay, Mira | Brief workflow #5; competitor wrappers stop at list-all |
| 7 | Sub-daily HRV deep-dive | `oura hrv-night <date> [--window 1m\|5m\|1h]` | 9/10 | Pulls `interbeat_interval` for the date; computes rolling RMSSD per window; outputs JSON/CSV | Sam, Jay | Brief workflow #8 ("sub-daily access at scale"); brief notes app barely surfaces it |
| 8 | Agent briefing | `oura brief [--days 7]` | 8/10 | Aggregates 7d vs 90d baselines across readiness/sleep/activity + recent tags from local store into a single agent-readable JSON/text block | Sam | Daveremy MCP has "trend analysis tool" (validates demand); no current wrapper bundles for agent context |
| 9 | Tag affinity ranking | `oura tag-affinity --metric <m> --top 10` | 8/10 | Iterates all distinct tags in `enhanced_tag`; runs per-tag delta vs untagged baseline for chosen metric; ranks by effect size | Mira, Jay | Tag system is unique to Oura; brief lists tag-conditioned cohort as #4 workflow — affinity is the inverse |
| 10 | Rolling stats | `oura roll <metric> --window 7d` | 7/10 | SQL window function over `daily_*`; emits per-day rolling mean/median/stddev | Sam | Brief priority #3 lists `roll`; building block other survivors depend on |
| 11 | Calendar/CSV join | `oura joincal <file.csv> --on day --metric <m>` | 7/10 | Joins user-provided day-keyed CSV (travel/meds/external workouts) to local Oura tables; emits joined rows + cohort split | Jay, Mira | Brief Notes flags cross-source joins as a worth-pre-computing data-layer pattern; no competitor does external joins |
| 12 | Explain night | `oura explain <date>` | 7/10 | Joins `daily_sleep`, `sleep`, `daily_readiness`, `enhanced_tag`, `workout`, body-temp delta on the chosen date | Mira, Jay | Brief data-layer joins on `day`; competitor MCPs only fetch single resources |

### Killed candidates

| Feature | Kill reason | Closest surviving sibling |
|---------|-------------|----------------------------|
| C8 Streak (`oura streak`) | Cute SQL but no honest weekly-use case for any named persona; gap-and-island queries are monthly-at-best curiosity | C1 compare (the general window primitive that covers the same questions) |
| C11 Body-temp early-warning (standalone) | Pure specialization of the alert primitive; standalone command bloats surface area for one threshold | C5 alert (kept; ships with `temp-watch` preset) |
| C13 Anomaly detector (standalone) | Same primitive as window-compare with a z-threshold; standalone command duplicates C1's machinery | C1 compare (kept; gains `--anomalies` flag) |
| C14 Sleep-stage compare (standalone) | Specialization of C1 to one metric family; doesn't earn its own command | C1 compare (kept; runs on any metric including stage minutes) |
