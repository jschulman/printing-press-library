---
name: pp-oura
description: "The only Oura CLI that treats your ring data as a queryable longitudinal dataset — full v2 coverage, local SQLite... Trigger phrases: `use oura`, `run oura`, `show me my readiness`, `how is my sleep trending`, `compare my last 14 days`, `check my HRV`, `readiness on alcohol days`, `sleep coach report`."
author: "user"
license: "Apache-2.0"
argument-hint: "<command> [args] | install cli|mcp"
allowed-tools: "Read Bash"
metadata:
  openclaw:
    requires:
      bins:
        - oura-pp-cli
---

# Oura — Printing Press CLI

## Prerequisites: Install the CLI

This skill drives the `oura-pp-cli` binary. **You must verify the CLI is installed before invoking any command from this skill.** If it is missing, install it first:

1. Install via the Printing Press installer:
   ```bash
   npx -y @mvanhorn/printing-press install oura --cli-only
   ```
2. Verify: `oura-pp-cli --version`
3. Ensure `$GOPATH/bin` (or `$HOME/go/bin`) is on `$PATH`.

If the `npx` install fails before this CLI has a public-library category, install Node or use the category-specific Go fallback after publish.

If `--version` reports "command not found" after install, the install step did not put the binary on `$PATH`. Do not proceed with skill commands until verification succeeds.

Sync every Oura v2 resource to a local SQLite store once, then run window comparisons (compare), correlation matrices (correlate), tag-conditioned cohorts (where-tag), threshold alerts (alert), and doctor-handoff reports (report) without another API call. Built for agent context, weekly reviews, and clinician handoffs — not another dashboard.

## When to Use This CLI

Reach for the `oura` CLI when you need the ring's data as a queryable dataset rather than a UI to scroll. It is the right tool for weekly reviews, sleep-coach handoffs, agent morning-briefings, hypothesis testing against your own tags ("do alcohol nights hurt readiness?"), and threshold alerts you can cron. It is not a dashboard — for always-on charts, the HomeAssistant or Grafana integrations are a better fit. For one-off questions about a single endpoint, agents should still prefer the typed sub-commands (`oura daily-sleep`, `oura sleep`, etc.) which auto-paginate and accept `--select`/`--json`.

## Unique Capabilities

These capabilities aren't available in any other tool for this API.

### Local state that compounds
- **`compare`** — Compare any daily metric over a recent window against a longer baseline, with delta, percent change, z-score, and an --anomalies flag to surface >2σ days.

  _Use when an agent or user asks how a recent stretch differs from baseline on any biometric. Pure local SQL — no API call, runs instantly after sync._

  ```bash
  oura compare readiness --window 14d --baseline 90d --json
  ```
- **`correlate`** — Pearson or Spearman correlation across joined daily metrics, returned as a matrix or top-K strongest pairs with r, n, and p.

  _Surface hidden relationships between sleep, HRV, activity, stress, and resilience. Agent-readable matrix; no extra Python notebook needed._

  ```bash
  oura correlate --metrics readiness,hrv,sleep_score --top-k 5 --json
  ```
- **`where-tag`** — Split days into cohorts by an enhanced_tag (e.g. "alcohol", "travel") and report per-cohort metric stats plus Welch's t-test.

  _Answer "do my drinking nights actually hurt my readiness?" — the question power users and coaches actually care about._

  ```bash
  oura where-tag alcohol --metric readiness --baseline 30d --json
  ```
- **`top`** — Top or bottom N nights ranked by sleep score with contributor breakdown (latency, efficiency, REM, deep, HRV).

  _Find the worst nights of the quarter and why. Faster than scrolling the app's calendar view._

  ```bash
  oura top sleep --bottom 5 --since 90d --explain --json
  ```
- **`hrv-night`** — Pull interbeat-interval samples for one night and compute rolling RMSSD per 1m/5m/1h window. Outputs JSON or CSV.

  _HRV deep-dives for any night without exporting and reloading in Python. Reproducible for sleep research._

  ```bash
  oura hrv-night 2026-05-09 --window 5m --csv
  ```
- **`tag-affinity`** — Rank every tag in the local enhanced_tag history by its effect size on a chosen metric (mean delta vs untagged baseline).

  _Discover which lifestyle tags most affect sleep/readiness without naming them upfront. Surfaces patterns the user hasn't noticed._

  ```bash
  oura tag-affinity --metric sleep_score --top 10 --json
  ```
- **`roll`** — Per-day rolling mean, median, and standard deviation over a chosen window for any daily metric.

  _Drop-in replacement for the Pandas snippet every QS user keeps rewriting._

  ```bash
  oura roll readiness --window 7d --json
  ```

### Workflow primitives
- **`report`** — Custom-window export of daily summaries plus workouts, sessions, and tags, rendered to CSV or markdown ready to share with a clinician or coach.

  _Sleep-coach handoff in one command. Faster than scrolling the app and screenshotting; reproducible across weekly reviews._

  ```bash
  oura report --start 2026-04-01 --end 2026-05-09 --format md --tags
  ```
- **`joincal`** — Join an external day-keyed CSV (travel days, meds, external workouts) to local Oura tables, returning joined rows plus per-cohort stats.

  _Test hypotheses against your own context — travel, medication, external workouts — without leaving the shell._

  ```bash
  oura joincal travel.csv --on day --metric readiness --json
  ```
- **`explain`** — Single-screen narrative for one date: joins daily_sleep, sleep, daily_readiness, enhanced_tag, workout, and body-temp delta.

  _Quick context for "what happened that night?" without bouncing between four screens in the app._

  ```bash
  oura explain 2026-05-09 --json
  ```

### Agent-native plumbing
- **`alert`** — Parse expressions like 'readiness<70 for 3d' or 'temp_deviation>0.5' against the local store; exit non-zero plus emit a JSON event when a breach is detected.

  _Cron-able health-trend monitoring without Grafana, InfluxDB, or HomeAssistant. Built for agent + shell workflows._

  ```bash
  oura alert "readiness<70 for 3d" --json
  ```
- **`brief`** — One-screen JSON or text summary of the last N days vs the rolling 90-day baseline across readiness, sleep, activity, and recent tags.

  _Drop into a morning-briefing agent. One call gets the model up to speed on recent biometrics._

  ```bash
  oura brief --days 7 --json
  ```

## Command Reference

**daily-activity** — Manage daily activity

- `oura-pp-cli daily-activity get` — Single Daily Activity Document
- `oura-pp-cli daily-activity list` — Multiple Daily Activity Documents

**daily-cardiovascular-age** — Manage daily cardiovascular age

- `oura-pp-cli daily-cardiovascular-age get` — Single Daily Cardiovascular Age Document
- `oura-pp-cli daily-cardiovascular-age list` — Multiple Daily Cardiovascular Age Documents

**daily-readiness** — Manage daily readiness

- `oura-pp-cli daily-readiness get` — Single Daily Readiness Document
- `oura-pp-cli daily-readiness list` — Multiple Daily Readiness Documents

**daily-resilience** — Manage daily resilience

- `oura-pp-cli daily-resilience get` — Single Daily Resilience Document
- `oura-pp-cli daily-resilience list` — Multiple Daily Resilience Documents

**daily-sleep** — Manage daily sleep

- `oura-pp-cli daily-sleep get` — Single Daily Sleep Document
- `oura-pp-cli daily-sleep list` — Multiple Daily Sleep Documents

**daily-spo2** — Manage daily spo2

- `oura-pp-cli daily-spo2 get` — Single Daily Spo2 Document
- `oura-pp-cli daily-spo2 list` — Multiple Daily Spo2 Documents

**daily-stress** — Manage daily stress

- `oura-pp-cli daily-stress get` — Single Daily Stress Document
- `oura-pp-cli daily-stress list` — Multiple Daily Stress Documents

**enhanced-tag** — Manage enhanced tag

- `oura-pp-cli enhanced-tag get` — Single Enhanced Tag Document
- `oura-pp-cli enhanced-tag list` — Multiple Enhanced Tag Documents

**heartrate** — Manage heartrate

- `oura-pp-cli heartrate` — Multiple Heartrate Documents

**interbeat-interval** — Manage interbeat interval

- `oura-pp-cli interbeat-interval` — Multiple Interbeat Interval Documents

**personal-info** — Manage personal info

- `oura-pp-cli personal-info` — Single Personal Info Document

**rest-mode-period** — Manage rest mode period

- `oura-pp-cli rest-mode-period get` — Single Rest Mode Period Document
- `oura-pp-cli rest-mode-period list` — Multiple Rest Mode Period Documents

**ring-battery-level** — Manage ring battery level

- `oura-pp-cli ring-battery-level` — Multiple Ring Battery Level Documents

**ring-configuration** — Manage ring configuration

- `oura-pp-cli ring-configuration get` — Single Ring Configuration Document
- `oura-pp-cli ring-configuration list` — Multiple Ring Configuration Documents

**session** — Manage session

- `oura-pp-cli session get` — Single Session Document
- `oura-pp-cli session list` — Multiple Session Documents

**sleep** — Manage sleep

- `oura-pp-cli sleep get` — Single Sleep Document
- `oura-pp-cli sleep list` — Multiple Sleep Documents

**sleep-time** — Manage sleep time

- `oura-pp-cli sleep-time get` — Single Sleep Time Document
- `oura-pp-cli sleep-time list` — Multiple Sleep Time Documents

**tag** — Manage tag

- `oura-pp-cli tag get` — Single Tag Document
- `oura-pp-cli tag list` — Multiple Tag Documents

**v-o2-max** — Manage v o2 max

- `oura-pp-cli v-o2-max get` — Single Vo2 Max Document
- `oura-pp-cli v-o2-max list` — Multiple Vo2 Max Documents

**webhook** — Manage webhook

- `oura-pp-cli webhook create` — Create Webhook Subscription
- `oura-pp-cli webhook delete` — Delete Webhook Subscription
- `oura-pp-cli webhook get` — Get Webhook Subscription
- `oura-pp-cli webhook list` — List Webhook Subscriptions
- `oura-pp-cli webhook renew` — Renew Webhook Subscription
- `oura-pp-cli webhook update` — Update Webhook Subscription

**workout** — Manage workout

- `oura-pp-cli workout get` — Single Workout Document
- `oura-pp-cli workout list` — Multiple Workout Documents


### Finding the right command

When you know what you want to do but not which command does it, ask the CLI directly:

```bash
oura-pp-cli which "<capability in your own words>"
```

`which` resolves a natural-language capability query to the best matching command from this CLI's curated feature index. Exit code `0` means at least one match; exit code `2` means no confident match — fall back to `--help` or use a narrower query.

## Recipes


### Worst sleep nights with explanation

```bash
oura top sleep --bottom 5 --since 90d --explain --agent --select day,score,contributors.deep_sleep,contributors.efficiency,contributors.latency
```

Pulls the five lowest-scoring nights in the last quarter and decomposes each into the contributor that dragged the score down. `--select` keeps the agent payload tight.

### Readiness on alcohol days vs baseline

```bash
oura where-tag alcohol --metric readiness --baseline 30d --json
```

Splits the last 30 days into nights tagged 'alcohol' versus the rest and reports mean readiness for each cohort plus a Welch's t. Answers the cohort question Oura's UI can't.

### Cron-able readiness alert

```bash
oura alert --preset hrv-crash --json
```

Non-zero exit (and a JSON event on stdout) when the HRV-crash preset trips. Pair with cron + a webhook in your shell for trend-based notifications without standing up a dashboard.

### Sleep-coach markdown handoff

```bash
oura report --start 2026-04-01 --end 2026-05-09 --format md --tags > april-may.md
```

Custom-window markdown ready to paste into a Notion doc or email. Includes daily summaries, workouts, and tag highlights for the window.

### Top-K correlated metrics in one call (uses --select on nested data)

```bash
oura correlate --metrics readiness,hrv,sleep_score,activity_score,stress --top-k 5 --agent --select pairs.metric_a,pairs.metric_b,pairs.r,pairs.n
```

Returns the five strongest pair correlations across the last 180 days. The dotted-path `--select` narrows the agent's payload to just the fields needed to act on the result.

## Auth Setup

Authenticate with an Oura Personal Access Token. Issue one at https://cloud.ouraring.com/personal-access-tokens, then `export OURA_RING_PAT=<token>` (or set it in `~/.config/oura-pp-cli/config.toml`). The CLI sends `Authorization: Bearer $OURA_RING_PAT` on every call. Run `oura doctor` to verify.

Run `oura-pp-cli doctor` to verify setup.

## Agent Mode

Add `--agent` to any command. Expands to: `--json --compact --no-input --no-color --yes`.

- **Pipeable** — JSON on stdout, errors on stderr
- **Filterable** — `--select` keeps a subset of fields. Dotted paths descend into nested structures; arrays traverse element-wise. Critical for keeping context small on verbose APIs:

  ```bash
  oura-pp-cli daily-activity list --agent --select id,name,status
  ```
- **Previewable** — `--dry-run` shows the request without sending
- **Offline-friendly** — sync/search commands can use the local SQLite store when available
- **Non-interactive** — never prompts, every input is a flag
- **Explicit retries** — use `--idempotent` only when an already-existing create should count as success, and `--ignore-missing` only when a missing delete target should count as success

### Response envelope

Commands that read from the local store or the API wrap output in a provenance envelope:

```json
{
  "meta": {"source": "live" | "local", "synced_at": "...", "reason": "..."},
  "results": <data>
}
```

Parse `.results` for data and `.meta.source` to know whether it's live or local. A human-readable `N results (live)` summary is printed to stderr only when stdout is a terminal — piped/agent consumers get pure JSON on stdout.

## Agent Feedback

When you (or the agent) notice something off about this CLI, record it:

```
oura-pp-cli feedback "the --since flag is inclusive but docs say exclusive"
oura-pp-cli feedback --stdin < notes.txt
oura-pp-cli feedback list --json --limit 10
```

Entries are stored locally at `~/.oura-pp-cli/feedback.jsonl`. They are never POSTed unless `OURA_FEEDBACK_ENDPOINT` is set AND either `--send` is passed or `OURA_FEEDBACK_AUTO_SEND=true`. Default behavior is local-only.

Write what *surprised* you, not a bug report. Short, specific, one line: that is the part that compounds.

## Output Delivery

Every command accepts `--deliver <sink>`. The output goes to the named sink in addition to (or instead of) stdout, so agents can route command results without hand-piping. Three sinks are supported:

| Sink | Effect |
|------|--------|
| `stdout` | Default; write to stdout only |
| `file:<path>` | Atomically write output to `<path>` (tmp + rename) |
| `webhook:<url>` | POST the output body to the URL (`application/json` or `application/x-ndjson` when `--compact`) |

Unknown schemes are refused with a structured error naming the supported set. Webhook failures return non-zero and log the URL + HTTP status on stderr.

## Named Profiles

A profile is a saved set of flag values, reused across invocations. Use it when a scheduled agent calls the same command every run with the same configuration - HeyGen's "Beacon" pattern.

```
oura-pp-cli profile save briefing --json
oura-pp-cli --profile briefing daily-activity list
oura-pp-cli profile list --json
oura-pp-cli profile show briefing
oura-pp-cli profile delete briefing --yes
```

Explicit flags always win over profile values; profile values win over defaults. `agent-context` lists all available profiles under `available_profiles` so introspecting agents discover them at runtime.

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 2 | Usage error (wrong arguments) |
| 3 | Resource not found |
| 4 | Authentication required |
| 5 | API error (upstream issue) |
| 7 | Rate limited (wait and retry) |
| 10 | Config error |

## Argument Parsing

Parse `$ARGUMENTS`:

1. **Empty, `help`, or `--help`** → show `oura-pp-cli --help` output
2. **Starts with `install`** → ends with `mcp` → MCP installation; otherwise → see Prerequisites above
3. **Anything else** → Direct Use (execute as CLI command with `--agent`)

## MCP Server Installation

Install the MCP binary from this CLI's published public-library entry or pre-built release, then register it:

```bash
claude mcp add oura-pp-mcp -- oura-pp-mcp
```

Verify: `claude mcp list`

## Direct Use

1. Check if installed: `which oura-pp-cli`
   If not found, offer to install (see Prerequisites at the top of this skill).
2. Match the user query to the best command from the Unique Capabilities and Command Reference above.
3. Execute with the `--agent` flag:
   ```bash
   oura-pp-cli <command> [subcommand] [args] --agent
   ```
4. If ambiguous, drill into subcommand help: `oura-pp-cli <command> --help`.

## Known Limitations

- `hrv-night` and `interbeat-interval` need a research-scope PAT — standard tokens get HTTP 401. Prefer `daily-readiness` for routine HRV trends if research scope is unavailable.
- `webhook list/get/create/update/delete/renew` need OAuth2 client credentials — a PAT returns 401. This CLI cannot manage webhook subscriptions; that is Oura's documented limit.
- `sync` currently only persists 7 of 21 resources to the local store. Until polish fixes the case mismatch, transcendence commands that depend on daily-* tables may return empty results.

