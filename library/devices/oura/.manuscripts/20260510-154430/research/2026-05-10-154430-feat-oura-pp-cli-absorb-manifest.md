# Oura CLI — Absorb Manifest

> Phase 1.5 absorb manifest. Every row in the **Absorbed** table is a feature
> we MUST build to match-or-beat the field. Every row in the **Transcendence**
> table is a feature only we can do because of the local SQLite store +
> cross-resource joins + agent-native shape. Generated from
> `2026-05-10-154430-feat-oura-pp-cli-brief.md` and
> `2026-05-10-154430-novel-features-brainstorm.md`.

## Source landscape

| Source | URL | Type | Why it's in the field |
|--------|-----|------|----------------------|
| hedgertronic/oura-ring | https://github.com/hedgertronic/oura-ring | Python SDK | Most-starred (~83) v2 SDK; 15 endpoint methods with sensible defaults; Pandas-friendly; no CLI |
| daveremy/oura-mcp | https://github.com/daveremy/oura-mcp | TS MCP+CLI+skill | Closest stack match; dual PAT/OAuth2; thin trend-analysis tool |
| turing-complet/python-ouraring | https://github.com/turing-complet/python-ouraring | Python SDK | OAuth+PAT, Pandas variant |
| arzzen/oura | https://github.com/arzzen/oura | Bash CLI | Interactive endpoint picker, CSV export |
| lertsoft/oura-ring-cli | https://github.com/lertsoft/oura-ring-cli | TS+Bun CLI | Modern stack but lightly featured |
| visionik/ouracli | https://github.com/visionik/ouracli | CLI | Terminal-chart output mode |
| 10+ MCP servers | (various) | MCP | All thin endpoint mirrors; none persists or aggregates |
| louispires HA / ExtremeEmpress ouradb / hagelstam Grafana | (various) | Dashboard | Owns the always-on dashboard lane |

## Absorbed (match or beat everything that exists)

| # | Feature | Best Source | Our Implementation | Added Value | Status |
|---|---------|-------------|--------------------|-------------|--------|
| 1 | Personal info (age, sex, height, weight, email) | hedgertronic, all MCPs | `oura personal-info [--json]` | Endpoint mirror; offline cached after sync; agent-native | shipping |
| 2 | Daily sleep summaries with score + contributors | hedgertronic, daveremy | `oura daily-sleep --start-date --end-date --limit --select --json --csv` | Cursor pagination handled; offline; --csv/--select | shipping |
| 3 | Per-night sleep detail (stages, latency, efficiency, HRV avg) | hedgertronic, daveremy | `oura sleep --start-date --end-date --json` | Pagination + offline + agent-native shape | shipping |
| 4 | Sleep time recommendations | hedgertronic | `oura sleep-time --start-date --end-date --json` | Cached + agent-native | shipping |
| 5 | Daily readiness scores + contributors + temp deviation | hedgertronic, daveremy | `oura daily-readiness --start-date --end-date --json` | Cached + agent-native + selectable fields | shipping |
| 6 | Daily activity (cal active, steps, met-mins) | hedgertronic, daveremy | `oura daily-activity --start-date --end-date --json` | Cached + agent-native | shipping |
| 7 | Daily stress (high/low/recovery time) | hedgertronic | `oura daily-stress --start-date --end-date --json` | Cached + agent-native | shipping |
| 8 | Daily resilience | hedgertronic | `oura daily-resilience --start-date --end-date --json` | Cached + agent-native | shipping |
| 9 | Daily SpO2 averages + breathing disturbance index | hedgertronic | `oura daily-spo2 --start-date --end-date --json` | Cached + agent-native | shipping |
| 10 | Daily cardiovascular age | hedgertronic | `oura daily-cardiovascular-age --start-date --end-date --json` | Cached + agent-native | shipping |
| 11 | VO2 max trajectory | hedgertronic | `oura vo2-max --start-date --end-date --json` | Cached + agent-native | shipping |
| 12 | Sub-daily heart-rate samples | hedgertronic | `oura heartrate --start-datetime --end-datetime --json` | Time-window paginated; CSV export | shipping |
| 13 | Sub-daily IBI samples | hedgertronic | `oura ibi --start-datetime --end-datetime --json` | Time-window paginated; CSV export | shipping |
| 14 | Workouts | hedgertronic, all MCPs | `oura workout --start-date --end-date --json` | Cached + agent-native | shipping |
| 15 | Sessions (meditations, naps) | hedgertronic | `oura session --start-date --end-date --json` | Cached + agent-native | shipping |
| 16 | Tag list (legacy) | hedgertronic | `oura tag --start-date --end-date --json` | Cached; FTS indexed | shipping |
| 17 | Enhanced tag list (current) | hedgertronic | `oura enhanced-tag --start-date --end-date --json` | Cached; FTS indexed | shipping |
| 18 | Rest mode periods | hedgertronic | `oura rest-mode --start-date --end-date --json` | Cached + agent-native | shipping |
| 19 | Ring configuration history | (no competitor) | `oura ring-config --json` | New surface — no one has this | shipping |
| 20 | Ring battery level history | (no competitor) | `oura ring-battery --start-date --end-date --json` | New surface — no one has this | shipping |
| 21 | Webhook subscription CRUD | (no competitor; only daveremy MCP touches it) | `oura webhook list/get/create/update/delete/renew [--confirm] [--dry-run]` | Full CRUD with `--dry-run` and `--confirm` gates | shipping |
| 22 | Local SQLite sync of all read resources | (none persist) | `oura sync [--since] [--full] [--resources <list>]` | Cursor pagination; per-resource last_synced_day; idempotent | shipping |
| 23 | SQL SELECT pass-through against local store | (none) | `oura sql "<SELECT ...>"` | Read-only SQL; supports composition with shell | shipping |
| 24 | FTS5 search over tags / comments / data JSON | (none) | `oura search "<term>" [--limit]` | Offline, regex-friendly | shipping |
| 25 | Auth + reachability diagnostic | daveremy | `oura doctor` | PAT detection, base URL probe, store sanity | shipping |
| 26 | Tabular output modes (json/csv/select/quiet/compact) | partial in MCPs | All list commands inherit `--json --csv --select --quiet --compact --limit` | Universal across surface | shipping |
| 27 | Transparent cursor pagination via `next_token` | broken in most MCPs | All list commands auto-paginate; `--no-paginate` opt-out | Works past two pages; no silent truncation | shipping |
| 28 | CSV export | arzzen bash | All list commands support `--csv` natively | First-class on every command | shipping |
| 29 | Dry-run preview of mutating webhook commands | (none) | `--dry-run` on webhook write commands | Safe to scriptedly preview before commit | shipping |
| 30 | MCP server for the same surface | daveremy, 10+ wrappers | Endpoint-mirror + intent tools auto-emitted from spec | All resources exposed; read-only annotated; intents for compare/correlate/report | shipping |

## Transcendence (only possible with our approach)

| # | Feature | Command | Score | Persona | Why Only We Can Do This |
|---|---------|---------|-------|---------|------------------------|
| 1 | Window compare | `oura compare <metric> --window 14d --baseline 90d [--anomalies]` | 10 | Jay, Sam | Local SQLite rolling-window aggregate; HRV-Balance pattern generalized to any metric; no wrapper offers it |
| 2 | Correlation matrix | `oura correlate [--metrics a,b,...] [--top-k 5]` | 10 | Sam | N×N Pearson/Spearman across joined `daily_*` tables; Oura Web only does pairwise |
| 3 | Tag-conditioned cohort | `oura where-tag "<tag>" --metric <m> --baseline 30d` | 10 | Mira, Jay | Joins `enhanced_tag` to `daily_*`; Welch's t between cohorts; Oura app cannot filter by tag |
| 4 | Doctor/coach report | `oura report --start <d> --end <d> --format csv\|md --tags` | 10 | Mira | Custom-window multi-resource assembly; Oura's Shareable Reports lock the timeframe |
| 5 | Threshold alert | `oura alert "<expr>" [--watch <interval>] [--json]` | 10 | Sam, Jay | Trend-window expression evaluator over local store; non-zero exit for cron-able alerting |
| 6 | Best/worst nights | `oura top sleep --bottom 5 --since 90d --explain` | 9 | Jay, Mira | ORDER BY on `daily_sleep` joined to `sleep` for stage breakdown + contributor explanation |
| 7 | Sub-daily HRV deep-dive | `oura hrv-night <date> [--window 1m\|5m\|1h]` | 9 | Sam, Jay | Pulls `interbeat_interval` for one date and computes rolling RMSSD; app barely surfaces sub-daily |
| 8 | Agent briefing | `oura brief [--days 7]` | 8 | Sam | Aggregates 7d vs 90d baselines across readiness/sleep/activity + recent tags into one agent-shaped block |
| 9 | Tag affinity ranking | `oura tag-affinity --metric <m> --top 10` | 8 | Mira, Jay | Iterates all distinct tags; per-tag delta vs untagged baseline; ranks by effect size |
| 10 | Rolling stats | `oura roll <metric> --window 7d` | 7 | Sam | SQL window function over `daily_*`; per-day rolling mean/median/stddev |
| 11 | Calendar/CSV join | `oura joincal <file.csv> --on day --metric <m>` | 7 | Jay, Mira | User-provided day-keyed CSV (travel/meds/external workouts) joined to local Oura tables |
| 12 | Explain night | `oura explain <date>` | 7 | Mira, Jay | Joins `daily_sleep` + `sleep` + `daily_readiness` + `enhanced_tag` + `workout` + body-temp delta for one date |
