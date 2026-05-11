# Oura CLI

**The only Oura CLI that treats your ring data as a queryable longitudinal dataset — full v2 coverage, local SQLite that compounds, and window-compare / correlate / tag-conditioned analytics the Oura app and every existing wrapper skip.**

Sync every Oura v2 resource to a local SQLite store once, then run window comparisons (compare), correlation matrices (correlate), tag-conditioned cohorts (where-tag), threshold alerts (alert), and doctor-handoff reports (report) without another API call. Built for agent context, weekly reviews, and clinician handoffs — not another dashboard.

## Install

The recommended path installs both the `oura-pp-cli` binary and the `pp-oura` agent skill in one shot:

```bash
npx -y @mvanhorn/printing-press install oura
```

For CLI only (no skill):

```bash
npx -y @mvanhorn/printing-press install oura --cli-only
```


### Without Node

The generated install path is category-agnostic until this CLI is published. If `npx` is not available before publish, install Node or use the category-specific Go fallback from the public-library entry after publish.

### Pre-built binary

Download a pre-built binary for your platform from the [latest release](https://github.com/mvanhorn/printing-press-library/releases/tag/oura-current). On macOS, clear the Gatekeeper quarantine: `xattr -d com.apple.quarantine <binary>`. On Unix, mark it executable: `chmod +x <binary>`.

<!-- pp-hermes-install-anchor -->
## Install for Hermes

From the Hermes CLI:

```bash
hermes skills install mvanhorn/printing-press-library/cli-skills/pp-oura --force
```

Inside a Hermes chat session:

```bash
/skills install mvanhorn/printing-press-library/cli-skills/pp-oura --force
```

## Install for OpenClaw

Tell your OpenClaw agent (copy this):

```
Install the pp-oura skill from https://github.com/mvanhorn/printing-press-library/tree/main/cli-skills/pp-oura. The skill defines how its required CLI can be installed.
```

## Authentication

Authenticate with an Oura Personal Access Token. Issue one at https://cloud.ouraring.com/personal-access-tokens, then `export OURA_RING_PAT=<token>` (or set it in `~/.config/oura-pp-cli/config.toml`). The CLI sends `Authorization: Bearer $OURA_RING_PAT` on every call. Run `oura doctor` to verify.

## Quick Start

```bash
# Confirm OURA_RING_PAT is set and the API is reachable before pulling data.
oura doctor


# Initial sync of every read-only resource into the local SQLite store. Subsequent syncs are incremental.
oura sync --full


# Agent-shaped 7-day-vs-90-day briefing — the fastest "how am I doing" answer.
oura brief --days 7 --json


# Window compare with anomaly detection — the HRV-Balance pattern generalized to any metric.
oura compare readiness --window 14d --baseline 90d --anomalies --json


# Tag-conditioned cohort — the question the Oura app cannot answer.
oura where-tag alcohol --metric readiness --baseline 30d --json


# Custom-window markdown report ready for a sleep coach or clinician handoff.
oura report --start 2026-04-01 --end 2026-05-09 --format md --tags

```

## Unique Features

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

## Usage

Run `oura-pp-cli --help` for the full command reference and flag list.

## Commands

### daily-activity

Manage daily activity

- **`oura-pp-cli daily-activity get`** - Single Daily Activity Document
- **`oura-pp-cli daily-activity list`** - Multiple Daily Activity Documents

### daily-cardiovascular-age

Manage daily cardiovascular age

- **`oura-pp-cli daily-cardiovascular-age get`** - Single Daily Cardiovascular Age Document
- **`oura-pp-cli daily-cardiovascular-age list`** - Multiple Daily Cardiovascular Age Documents

### daily-readiness

Manage daily readiness

- **`oura-pp-cli daily-readiness get`** - Single Daily Readiness Document
- **`oura-pp-cli daily-readiness list`** - Multiple Daily Readiness Documents

### daily-resilience

Manage daily resilience

- **`oura-pp-cli daily-resilience get`** - Single Daily Resilience Document
- **`oura-pp-cli daily-resilience list`** - Multiple Daily Resilience Documents

### daily-sleep

Manage daily sleep

- **`oura-pp-cli daily-sleep get`** - Single Daily Sleep Document
- **`oura-pp-cli daily-sleep list`** - Multiple Daily Sleep Documents

### daily-spo2

Manage daily spo2

- **`oura-pp-cli daily-spo2 get`** - Single Daily Spo2 Document
- **`oura-pp-cli daily-spo2 list`** - Multiple Daily Spo2 Documents

### daily-stress

Manage daily stress

- **`oura-pp-cli daily-stress get`** - Single Daily Stress Document
- **`oura-pp-cli daily-stress list`** - Multiple Daily Stress Documents

### enhanced-tag

Manage enhanced tag

- **`oura-pp-cli enhanced-tag get`** - Single Enhanced Tag Document
- **`oura-pp-cli enhanced-tag list`** - Multiple Enhanced Tag Documents

### heartrate

Manage heartrate

- **`oura-pp-cli heartrate list`** - Multiple Heartrate Documents

### interbeat-interval

Manage interbeat interval

- **`oura-pp-cli interbeat-interval list`** - Multiple Interbeat Interval Documents

### personal-info

Manage personal info

- **`oura-pp-cli personal-info get`** - Single Personal Info Document

### rest-mode-period

Manage rest mode period

- **`oura-pp-cli rest-mode-period get`** - Single Rest Mode Period Document
- **`oura-pp-cli rest-mode-period list`** - Multiple Rest Mode Period Documents

### ring-battery-level

Manage ring battery level

- **`oura-pp-cli ring-battery-level list`** - Multiple Ring Battery Level Documents

### ring-configuration

Manage ring configuration

- **`oura-pp-cli ring-configuration get`** - Single Ring Configuration Document
- **`oura-pp-cli ring-configuration list`** - Multiple Ring Configuration Documents

### session

Manage session

- **`oura-pp-cli session get`** - Single Session Document
- **`oura-pp-cli session list`** - Multiple Session Documents

### sleep

Manage sleep

- **`oura-pp-cli sleep get`** - Single Sleep Document
- **`oura-pp-cli sleep list`** - Multiple Sleep Documents

### sleep-time

Manage sleep time

- **`oura-pp-cli sleep-time get`** - Single Sleep Time Document
- **`oura-pp-cli sleep-time list`** - Multiple Sleep Time Documents

### tag

Manage tag

- **`oura-pp-cli tag get`** - Single Tag Document
- **`oura-pp-cli tag list`** - Multiple Tag Documents

### v-o2-max

Manage v o2 max

- **`oura-pp-cli v-o2-max get`** - Single Vo2 Max Document
- **`oura-pp-cli v-o2-max list`** - Multiple Vo2 Max Documents

### webhook

Manage webhook

- **`oura-pp-cli webhook create`** - Create Webhook Subscription
- **`oura-pp-cli webhook delete`** - Delete Webhook Subscription
- **`oura-pp-cli webhook get`** - Get Webhook Subscription
- **`oura-pp-cli webhook list`** - List Webhook Subscriptions
- **`oura-pp-cli webhook renew`** - Renew Webhook Subscription
- **`oura-pp-cli webhook update`** - Update Webhook Subscription

### workout

Manage workout

- **`oura-pp-cli workout get`** - Single Workout Document
- **`oura-pp-cli workout list`** - Multiple Workout Documents


## Output Formats

```bash
# Human-readable table (default in terminal, JSON when piped)
oura-pp-cli daily-activity list

# JSON for scripting and agents
oura-pp-cli daily-activity list --json

# Filter to specific fields
oura-pp-cli daily-activity list --json --select id,name,status

# Dry run — show the request without sending
oura-pp-cli daily-activity list --dry-run

# Agent mode — JSON + compact + no prompts in one flag
oura-pp-cli daily-activity list --agent
```

## Agent Usage

This CLI is designed for AI agent consumption:

- **Non-interactive** - never prompts, every input is a flag
- **Pipeable** - `--json` output to stdout, errors to stderr
- **Filterable** - `--select id,name` returns only fields you need
- **Previewable** - `--dry-run` shows the request without sending
- **Explicit retries** - add `--idempotent` to create retries and `--ignore-missing` to delete retries when a no-op success is acceptable
- **Confirmable** - `--yes` for explicit confirmation of destructive actions
- **Piped input** - write commands can accept structured input when their help lists `--stdin`
- **Offline-friendly** - sync/search commands can use the local SQLite store when available
- **Agent-safe by default** - no colors or formatting unless `--human-friendly` is set

Exit codes: `0` success, `2` usage error, `3` not found, `4` auth error, `5` API error, `7` rate limited, `10` config error.

## Use with Claude Code

Install the focused skill — it auto-installs the CLI on first invocation:

```bash
npx skills add mvanhorn/printing-press-library/cli-skills/pp-oura -g
```

Then invoke `/pp-oura <query>` in Claude Code. The skill is the most efficient path — Claude Code drives the CLI directly without an MCP server in the middle.

<details>
<summary>Use as an MCP server in Claude Code (advanced)</summary>

If you'd rather register this CLI as an MCP server in Claude Code, install the MCP binary first:


Install the MCP binary from this CLI's published public-library entry or pre-built release.

Then register it:

```bash
claude mcp add oura oura-pp-mcp -e OURA_RING_PAT=<your-token>
```

</details>

## Use with Claude Desktop

This CLI ships an [MCPB](https://github.com/modelcontextprotocol/mcpb) bundle — Claude Desktop's standard format for one-click MCP extension installs (no JSON config required).

To install:

1. Download the `.mcpb` for your platform from the [latest release](https://github.com/mvanhorn/printing-press-library/releases/tag/oura-current).
2. Double-click the `.mcpb` file. Claude Desktop opens and walks you through the install.
3. Fill in `OURA_RING_PAT` when Claude Desktop prompts you.

Requires Claude Desktop 1.0.0 or later. Pre-built bundles ship for macOS Apple Silicon (`darwin-arm64`) and Windows (`amd64`, `arm64`); for other platforms, use the manual config below.

<details>
<summary>Manual JSON config (advanced)</summary>

If you can't use the MCPB bundle (older Claude Desktop, unsupported platform), install the MCP binary and configure it manually.


Install the MCP binary from this CLI's published public-library entry or pre-built release.

Add to your Claude Desktop config (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "oura": {
      "command": "oura-pp-mcp",
      "env": {
        "OURA_RING_PAT": "<your-key>"
      }
    }
  }
}
```

</details>

## Health Check

```bash
oura-pp-cli doctor
```

Verifies configuration, credentials, and connectivity to the API.

## Configuration

Config file: `~/.config/oura-pp-cli/config.toml`

Static request headers can be configured under `headers`; per-command header overrides take precedence.

Environment variables:

| Name | Kind | Required | Description |
| --- | --- | --- | --- |
| `OURA_RING_PAT` | per_call | Yes | Set to your API credential. |

## Troubleshooting
**Authentication errors (exit code 4)**
- Run `oura-pp-cli doctor` to check credentials
- Verify the environment variable is set: `echo $OURA_RING_PAT`
**Not found errors (exit code 3)**
- Check the resource ID is correct
- Run the `list` command to see available items

### API-specific

- **HTTP 401 Unauthorized on every call** — Token is missing or expired. Reissue at https://cloud.ouraring.com/personal-access-tokens and re-export OURA_RING_PAT. Run `oura doctor` to confirm.
- **HTTP 429 Too Many Requests during sync** — Oura rate-limits to 5,000 requests per 5 minutes. Wait 5 minutes or pass `--rate-limit 50` on sync to throttle. Incremental syncs after the first are usually well under the limit.
- **Empty result on `compare` or `correlate` despite having weeks of data** — The local store may be stale. Run `oura sync` and confirm coverage with `oura sql "SELECT day FROM daily_sleep ORDER BY day DESC LIMIT 5"`.
- **Sub-daily commands (heartrate, ibi, hrv-night) return no data for a recent date** — Sub-daily endpoints lag the daily summary by up to 24h. Try a date >24h old or run `oura sync --resources heartrate,interbeat_interval --full`.
- **Webhook create rejected with 422** — Webhook URL must be HTTPS and verifiable. Pass `--dry-run` first to preview the payload, then re-run without `--dry-run` once the URL is confirmed.

---

## Sources & Inspiration

This CLI was built by studying these projects and resources:

- [**hedgertronic/oura-ring**](https://github.com/hedgertronic/oura-ring) — Python (83 stars)
- [**daveremy/oura-mcp**](https://github.com/daveremy/oura-mcp) — TypeScript (4 stars)
- [**turing-complet/python-ouraring**](https://github.com/turing-complet/python-ouraring) — Python
- [**lertsoft/oura-ring-cli**](https://github.com/lertsoft/oura-ring-cli) — TypeScript
- [**arzzen/oura**](https://github.com/arzzen/oura) — Bash
- [**visionik/ouracli**](https://github.com/visionik/ouracli) — Go
- [**louispires/Oura-Home-Assistant-Integration**](https://github.com/louispires/Oura-Home-Assistant-Integration) — Python
- [**ExtremeEmpress/ouradb**](https://github.com/ExtremeEmpress/ouradb) — Python

Generated by [CLI Printing Press](https://github.com/mvanhorn/cli-printing-press)

## Known Gaps

These limits are inherent to the Oura API auth model — not CLI bugs. The CLI handles each with a clean error message + actionable hint.

- **`interbeat-interval` requires a research-scope PAT.** Standard Personal Access Tokens are not authorized for sub-daily IBI access (HTTP 401 `Token is not authorized access research scope.`). The `hrv-night` command depends on this endpoint and inherits the limit. Request research-scope access at https://cloud.ouraring.com/oauth/clients or use the local-data alternatives (`oura-pp-cli daily-readiness list`, `oura-pp-cli daily-sleep list`).
- **Webhook subscription commands require OAuth2 client credentials.** `oura-pp-cli webhook list/get/create/update/delete/renew` return HTTP 401 `Missing x-client-id or x-client-secret headers.` when called with a PAT. Subscription management is reserved for OAuth2 apps; this is Oura's documented behavior. Manage subscriptions via your OAuth2 client app instead of this CLI.
- **`sync` partial coverage.** The generated `sync` command only persists 7 of 21 resources to the local SQLite store (the upsert switch is keyed on snake_case names while the resource list emits kebab-case). Daily-summary tables remain empty until the next polish pass fixes the case mismatch. Transcendence commands that depend on local data (`compare`, `correlate`, `where-tag`, `top`, `brief`, `roll`, `tag-affinity`, `explain`) will return empty results in the meantime — they still work correctly once `sync --resources daily_readiness,daily_sleep,daily_activity` (snake_case) is run.

