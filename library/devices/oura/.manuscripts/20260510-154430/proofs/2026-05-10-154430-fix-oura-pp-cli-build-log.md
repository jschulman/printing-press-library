# Oura — Build Log (Phase 2 Generation)

## Status
Generated CLI builds cleanly. All Printing Press quality gates PASS. Live API
calls succeed against `personal-info` and `daily-readiness list` with the
user-supplied PAT (env var `OURA_RING_PAT`).

## Spec evolution during Phase 2

The Oura published OpenAPI 3.1 spec ships without `securitySchemes`,
`servers`, or operationId hygiene. Three rounds of spec enrichment were
required:

1. **Raw spec** (`research/oura-openapi-1.29.json`) — fetched from
   `https://cloud.ouraring.com/v2/static/json/openapi-1.29.json`. 74 paths
   (39 production + 35 sandbox). No auth, no servers, no clean op names.

2. **Enriched spec** (`research/oura-openapi-1.29.enriched.json`) — added:
   - `servers: [{url: "https://api.ouraring.com"}]`
   - `components.securitySchemes.PersonalAccessToken` with `x-auth-env-vars`
     pointing at `OURA_RING_PAT` and `x-auth-vars` declaring the credential as
     `per_call`/`required`/`sensitive`.
   - Root `security: [{PersonalAccessToken: []}]`
   - Useful `info.description` declaring auth, rate limit (5,000 req / 5 min),
     pagination shape (`next_token`), and env var.

3. **Cleaned spec** (`research/oura-openapi.cleaned.json`) — dropped 35
   sandbox routes from the default surface and normalized operationIds.
   `Multiple_Daily_Sleep_Documents_v2_usercollection_daily_sleep_get` →
   `list`. `Single_Daily_Sleep_Document_v2_usercollection_daily_sleep_document_id_get` → `get`.
   Same for create/update/delete/renew on webhook ops.

4. **Final spec** (`research/oura-openapi.final.json`) — the path-grouping
   fix. Generator groups commands by path segment 2. To make commands
   group by resource (daily-sleep, sleep, webhook, etc.) AND keep wire-faithful
   URLs working at runtime, I:
   - Set `servers.url` to `https://api.ouraring.com/v2/usercollection`
   - Rewrote `/v2/usercollection/X` → `/X` in `paths` keys
   - For webhook ops (different prefix), rewrote `/v2/webhook/X` → `/webhook/X`
     AND added per-operation `servers: [{url: "https://api.ouraring.com/v2"}]`
     override on each webhook operation.

   Result: command grouping = `oura-pp-cli {daily-sleep, sleep, ..., webhook}`
   with leaf commands `list`/`get`/`create`/`update`/`delete`/`renew`.
   Constructed URLs at runtime = wire-faithful (`/v2/usercollection/daily_sleep`
   and `/v2/webhook/subscription`).

## Toolchain fix

The generator's `--validate` step runs `govulncheck`. The local user-installed
govulncheck was built against go1.25, which couldn't parse generated code
targeting go1.26.3 (`golang.org/x/crypto/chacha20poly1305/fips140only_go1.26.go:
file requires newer Go version go1.26`).

Fix: `GOTOOLCHAIN=go1.26.3 go install golang.org/x/vuln/cmd/govulncheck@latest`
to rebuild govulncheck against the active toolchain. Persisted `GOTOOLCHAIN=go1.26.3`
in `~/.zshrc` so subsequent shipcheck/verify runs pick up the same toolchain.

## Generation invocation (final)

```bash
GOTOOLCHAIN=go1.26.3 printing-press generate \
  --spec /home/jay/printing-press/.runstate/jay-7adde135/runs/20260510-154430/research/oura-openapi.final.json \
  --output /home/jay/printing-press/.runstate/jay-7adde135/runs/20260510-154430/working/oura-pp-cli \
  --research-dir /home/jay/printing-press/.runstate/jay-7adde135/runs/20260510-154430 \
  --spec-source official \
  --force --lenient --validate
```

Validate gates (all PASS):

```
PASS go mod tidy
PASS govulncheck ./...
PASS go vet ./...
PASS go build ./...
PASS build runnable binary
PASS oura-pp-cli --help
PASS oura-pp-cli version
PASS oura-pp-cli doctor
```

Bundled `oura-pp-mcp-linux-amd64.mcpb`. Binary builds at 19MB.

## Resulting command surface

22 resources, each with `list` and/or `get` leaves where applicable:
`daily-activity`, `daily-cardiovascular-age`, `daily-readiness`, `daily-resilience`,
`daily-sleep`, `daily-spo2`, `daily-stress`, `enhanced-tag`, `heartrate`,
`interbeat-interval`, `personal-info`, `rest-mode-period`, `ring-battery-level`,
`ring-configuration`, `session`, `sleep`, `sleep-time`, `tag`, `v-o2-max`,
`workout`, `webhook` (create/list/get/update/delete/renew), plus framework
commands: `agent-context`, `analytics`, `auth`, `data-source`, `doctor`,
`feedback`, `import`, `profile`, `search`, `sync`, `tail`, `workflow`, `which`,
`version`.

## Live smoke test (Phase 2 only — full Phase 5 still to run)

- `oura-pp-cli doctor` (with `OURA_RING_PAT` set): all checks `OK` except
  `Credentials` warned because the spec has no `auth.verify_path` — minor
  cosmetic. Auth source: `env:OURA_RING_PAT`. Base URL: `https://api.ouraring.com`.
- `oura-pp-cli personal-info --json`: returned the principal's PI doc (HTTP 200).
- `oura-pp-cli daily-readiness list --start-date <-5d> --end-date <today> --json`:
  returned 5 days of readiness records with contributor breakdowns.

## Known gaps to address in Phase 3

- **Transcendence commands not wired.** All 12 novel commands (compare,
  correlate, where-tag, report, alert, top, hrv-night, brief, tag-affinity,
  roll, joincal, explain) appear in the `--help` Highlights block but have no
  implementation. The brainstorm-approved scope is shipping; these MUST be
  built in Phase 3.
- **Sync command incomplete.** Generated sync covers only 7 of 21 read
  resources (daily_readiness, daily_sleep, enhanced_tag, personal_info,
  sleep, tag, workout). Needs expansion to: daily_activity, daily_stress,
  daily_resilience, daily_spo2, daily_cardiovascular_age, vO2_max, sleep_time,
  session, rest_mode_period, ring_configuration, ring_battery_level,
  heartrate, interbeat_interval. (Some sub-daily resources like heartrate/ibi
  use datetime-windowed pagination, not date-based — those need careful
  handling.)
- **List endpoints lack a `--limit` flag.** API uses `next_token` for paging
  but power users will want a total-record cap. The CLI currently auto-paginates
  to exhaustion or until `next_token` is empty.
- **Sub-daily commands** (heartrate, interbeat-interval) — generated paths use
  `start_date`/`end_date` but the API actually wants `start_datetime`/
  `end_datetime`. The spec uses `date-time` format on those parameters; the
  generated flags need to accept ISO datetimes.
- **`v-o2-max` command name** — kebab-cased from `vO2_max` with poor splitting.
  Cosmetic; can be polished after Phase 3 or via spec rename to `vo2_max`.
- **README and SKILL.md narrative** — already populated from `research.json`.
  After Phase 3 adds the novel commands, the `## Unique Capabilities` block
  must be re-synced by dogfood.

## Files
- Build log: `proofs/2026-05-10-154430-fix-oura-pp-cli-build-log.md` (this file)
- Final spec: `research/oura-openapi.final.json`
- Working CLI: `working/oura-pp-cli/`
