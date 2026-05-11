# Phase 4.8 + 4.9 SKILL/README Audit — Oura CLI

## Errors (3)

- `[error] README.md:463` — Troubleshooting recommends `oura sql "SELECT day FROM daily_sleep ..."` but `sql` is not a registered subcommand on the actual binary (`./oura-pp-cli sql` returns `unknown command "sql"`). The absorb manifest listed it as "shipping" but it never made it into the CLI. **Fix:** Remove the SQL pass-through guidance or restore the `sql` subcommand.

- `[error] README.md:61,65,69,73,77,81,389,455,461` and `SKILL.md:48,55,62,69,76,83,90,99,106,113,122,129,256,264,272,280,288,295,297` — Every recipe, quick-start, and troubleshooting line uses bare `oura` as the binary name, but the actual binary is `oura-pp-cli` and no alias is created at install. A user copy-pasting any recipe gets `command not found`. **Fix:** Replace every bare `oura` invocation with `oura-pp-cli` (or document an `oura` symlink/alias in install instructions). research.json `narrative.quickstart` and `narrative.recipes` need the same fix at the source.

- `[error] SKILL.md:225-232 / README.md:314-323` — Webhook CRUD commands are listed without any note that the Oura webhook API requires OAuth2 client credentials — a PAT returns 401 on every webhook call. **Fix:** Add a one-line warning: "Webhook subscription endpoints require OAuth2 client credentials, not a PAT. Calls authenticated with `OURA_RING_PAT` will return 401."

## Warnings (5)

- `[warning] v-o2-max naming` — kebab-cased from `vO2_max` with poor splitting. Cosmetic; consider a Cobra alias `vo2-max` → `v-o2-max`.
- `[warning] SKILL.md:174-176,178-180,184,193` — Command Reference lists `heartrate`, `interbeat-interval`, `personal-info`, and `ring-battery-level` without subcommands, but README.md:245,251,257,270 lists them with explicit `list`/`get`. The actual CLI has them as leaves (no sub-tree). Align both files to the leaf shape.
- `[warning] SKILL.md:3` — Frontmatter description is truncated mid-sentence ("...local SQLite..."). End with a complete clause.
- `[warning] SKILL.md:295 / README.md:55` — Auth narrative says `Run `oura doctor` to verify` (bare `oura`); should be `oura-pp-cli doctor`.
- `[warning] SKILL.md:272` — Recipe header "Cron-able readiness alert" doesn't match the preset (`hrv-crash` checks HRV, not readiness). Either rename the recipe or switch to a readiness expression.

## Passed checks
- Trigger phrases → real capabilities ✓
- Novel-feature set 12/12 matches `novel_features_built` ✓
- Per-command flag shapes match documented examples ✓
- Brand "Oura" capitalized correctly throughout ✓
- No placeholder literals ✓
- No marketing-copy smell ✓
- Exit-code table consistent ✓
- Config path consistent ✓

## Disposition
Deferring all 3 errors and 5 warnings to **Phase 5.5 polish** for autonomous resolution. Phase 5 live dogfood will use `oura-pp-cli` directly (the dogfood runner doesn't read README/SKILL), so these don't block Phase 5.

Polish will:
1. Patch `research.json` narrative entries to use `oura-pp-cli` and re-render
2. Remove or restore the `sql` subcommand
3. Add webhook OAuth2 disclosure
4. Align heartrate/interbeat-interval/personal-info/ring-battery-level in README to leaf shape
5. Fix SKILL frontmatter truncation and alert recipe heading
