# Oura CLI Brief

## API Identity
- Domain: Oura Ring biometrics — sleep, readiness, activity, stress, resilience, HRV, SpO2, cardiovascular age, VO2 max, body-temp deviation, heart rate, IBI, workouts, sessions, tags, ring config/battery, webhooks.
- Base URL: `https://api.ouraring.com` (NOT `cloud.ouraring.com` — the cloud host serves docs only; live probe of `cloud.ouraring.com/v2/usercollection/personal_info` returned 404 while `api.ouraring.com/v2/usercollection/personal_info` returned 200).
- Spec: OpenAPI 3.1.0 from `https://cloud.ouraring.com/v2/static/json/openapi-1.29.json`, 74 paths total (39 production `/v2/usercollection/*` + 35 `/v2/sandbox/usercollection/*` test mirrors + 3 webhook). No `security`, `servers`, or `components.securitySchemes` populated in the spec — agent must enrich pre-generation.
- Users: ring owners running quantified-self workflows; data scientists; coaches/sleep clinicians; agent-builders who want a structured tool surface for sleep/recovery context.
- Data profile: time-series, day-keyed (`day` = ISO date) with sub-daily samples on heartrate/IBI; high gravity entities are `daily_sleep`, `sleep`, `daily_readiness`, `daily_activity`, `tag`/`enhanced_tag`, `workout`, `heartrate`. All endpoints are read-only except the webhook subscription set (POST/PUT/DELETE on `/v2/webhook/subscription`). All endpoints accept `start_date`/`end_date` and return `next_token` cursor pagination.

## Reachability Risk
- [None] Live probe at 2026-05-10 succeeded against `/v2/usercollection/personal_info` (200) and `/v2/usercollection/daily_readiness?start_date=2026-05-03&end_date=2026-05-10` (200, 8 records). No bot detection, no challenge headers, no CDN protection observed. Plain HTTP/JSON with Bearer auth; standard HTTP transport works.

## Auth
- Type: `bearer_token` (Personal Access Token).
- Header: `Authorization: Bearer <token>`.
- Env var: `OURA_RING_PAT` (user-supplied; the principal's existing token is named with the `_RING_` infix).
- Token issuance: `https://cloud.ouraring.com/personal-access-tokens` (issued in the user portal). OAuth2 also supported by the API but explicitly out of scope for v1 of the CLI — PAT-only is simpler and matches every popular wrapper (hedgertronic, daveremy, all MCP servers as of March 2026). One vendor blog post claims PAT is being deprecated, but the portal still issues them and the live probe accepts them today; PAT-first is safe.
- Rate limit: **5,000 requests / 5 minutes → HTTP 429**. (https://cloud.ouraring.com/docs/error-handling)
- Pagination: `next_token` query parameter. Long ranges silently truncate if not handled.

## Top Workflows (from QS forum, irenevdb blog, Oura's own Trends docs, and Reddit /r/ouraring)
1. **Long-range CSV/Parquet export** for spreadsheet/R/Python analysis (Oura's own export is daily-summary only, no sub-daily heartrate/IBI in same flow).
2. **Window comparison** ("last 14 days vs 90-day baseline", "this week vs last week") — HRV Balance literally does this for one metric, power users want it for everything.
3. **N×N metric correlation** — Oura on the Web computes pairwise `r` for two metrics; nobody offers a full correlation matrix or top-K correlations.
4. **Tag-conditioned cohort analysis** ("readiness on days I drank alcohol", "HRV after travel days") joining `enhanced_tag` with daily metrics.
5. **Find best/worst night** (top-K query over sleep score with contributor context).
6. **Doctor / sleep-coach handoff report** — custom-window PDF/CSV; Oura's built-in Shareable Reports lock the timeframe.
7. **Alerts on threshold breach** ("readiness < 70 three days in a row", "body-temp deviation > 0.5 °C").
8. **Sub-daily heartrate/IBI access at scale** for HRV deep-dives (API exposes it; app barely surfaces it).

## Table Stakes (what every Oura tool must match)
- All endpoint coverage for the 22 resource families.
- `start_date` / `end_date` flags with sensible defaults (last 24h for sub-daily, last 7 days for daily metrics — hedgertronic's pattern).
- `next_token` pagination handled transparently.
- `Authorization: Bearer` from env var; clear `doctor` to validate.
- JSON output by default for agents; tabular for humans.

## Data Layer
- Primary entities (one table each, day-keyed where possible):
  - `daily_sleep`, `sleep`, `sleep_time`, `daily_readiness`, `daily_activity`, `daily_stress`, `daily_resilience`, `daily_spo2`, `daily_cardiovascular_age`, `vO2_max`, `workout`, `session`, `tag`, `enhanced_tag`, `rest_mode_period`, `heartrate` (sub-daily), `interbeat_interval` (sub-daily), `personal_info` (singleton), `ring_battery_level`, `ring_configuration`, `webhook_subscription`.
- Sync cursor: per-resource `last_synced_day` plus `next_token` pagination chain.
- FTS/search: full-text search on `tag.tags`, `enhanced_tag.tag_type_code`, `enhanced_tag.comment`, `workout.activity`, `session.type`, plus generic `data` JSON FTS.
- Joins worth pre-computing: every `daily_*` resource joined on `day`; `tag`/`enhanced_tag` joined on `start_time::date`; `workout`/`session` joined on `start_datetime::date`; `heartrate`/`ibi` joined on `start_datetime::date` for sub-daily roll-ups.

## Codebase Intelligence (the closest prior art)
- **daveremy/oura-mcp** (March 2026, TS, MCP + CLI + Claude skill, ~4 stars) — dual PAT/OAuth2, token store at `~/.oura-mcp/config.json`, ~10 MCP tools, has a "trend analysis" tool. Thin wrapper; no aggregation, no joins, no alerting. Stack-match closest to what I'm building.
- **hedgertronic/oura-ring** (~83 stars, Python SDK) — 15 endpoint methods, sensible defaults (last-24h for sub-daily), Pandas-friendly. **No CLI, no analytics.** The SDK leader, but only an SDK.
- **lertsoft/oura-ring-cli** (TS+Bun, Jan 2026) — recent and modern; very lightly featured.
- **arzzen/oura** (bash) — interactive endpoint picker, CSV export. Minimal.
- **visionik/ouracli** — terminal-chart output mode; novel angle but otherwise basic.
- **HA / Grafana ecosystem** (louispires HA integration, ExtremeEmpress/ouradb InfluxDB+Grafana stack, raylenmargono Sleep Coach dashboard) — owns the "always-on dashboard" lane.
- **MCP saturation** — 10+ MCP servers exist; all are thin tool-mirrors. None offers analytics or persisted local state.

## Product Thesis
- **Name:** `oura` (root command, bare verb — matches the daveremy precedent and reads cleanly: `oura sync`, `oura sleep list`, `oura compare`).
- **Why it should exist:** the Python SDK lane is owned (hedgertronic), the MCP-wrapper lane is saturated and shallow (daveremy + 10 others), the dashboard lane is owned (Grafana/HA). **The "scriptable longitudinal analytics from the terminal, agent-native, with a local SQLite that compounds over months" lane is wide open.** That's the open differentiator.
- **One-line:** *The only Oura CLI that treats your ring data as a queryable longitudinal dataset — full v2 coverage, local SQLite that compounds, and window-compare / correlation / tag-conditioned analytics that the Oura app and every existing wrapper skip.*

## Build Priorities
1. **Foundation:** local SQLite store mirroring all 21 production resources, `sync --since`/`--full` with `next_token` pagination, FTS5 on tags/comments, `sql` SELECT pass-through, `doctor`, `search`.
2. **Absorb:** every read endpoint as a typed command with `--json`/`--csv`/`--select`/`--limit`/`--start-date`/`--end-date`; webhook CRUD for completeness; `personal_info`; `ring`.
3. **Transcend (the differentiator):** `compare` (window-vs-window diff), `correlate` (N×N matrix or top-K), `where-tag` (cohort filter), `top` (best/worst N nights/days with contributor breakdown), `streak`, `report` (custom-window doctor/coach PDF/CSV), `alert` (threshold checks with three-day-trend logic), `roll` (rolling window averages), `joincal` (calendar/CSV join on day).

## Notes
- Sandbox routes (`/v2/sandbox/usercollection/*`) are test mirrors — generate as a `sandbox` sub-tree (or skip from default surface and expose via `--sandbox`); they double the count for no user value otherwise.
- The webhook resource is the only mutating surface; gate write operations behind `--confirm` and a clear `--dry-run`.
- `cliutil.CleanText` and `cliutil.FanoutRun` aren't needed (no HTML extraction, no multi-source fan-out).
