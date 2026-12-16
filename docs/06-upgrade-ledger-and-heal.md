# 06. Upgrade, ledger, heal and fallback

How the wrapper build (see [03](03-wrapper-build.md)) survives CRM upgrades, and how it fails safely. The tool names (`crmc check`, `upgrade`, `pin`) are from our prototype CLI.

## The ledger and lock

Every customization is an entry that names the upstream file it touches and the anchor it needs. A lock records the upstream commit and the blob hashes of the files the entries depend on. The flow for each CRM upgrade:

1. **check** compares the lock with the checked-out CRM. A changed upstream file is reported as **DRIFT** and blocks the build.
2. **upgrade `--ref <version>`** re-runs each entry's transform against the new upstream and classifies it:
   - **UNCHANGED**: upstream did not touch what the entry needs.
   - **REPIN**: the file changed but the anchor still matches exactly once and the result parses; the lock entry is updated.
   - **BROKEN**: the anchor is missing or ambiguous. A human ports it by hand on a branch.
3. **pin** records the new lock. A pin that would silently accept drift is refused.
4. **test** and **build** run, then a browser check.

Measured results:

- Replay of 58 upstream changes: the SFC codemod matched 56, an ast-grep variant matched 53, whole-file overlay 13, and a 3-way merge of a fork 39.
- A real 16.7.0 to 16.9.0 upgrade on a disposable bench (moved the way `bench update` would: checkout, pip, migrate, stock build): check reported DRIFT, upgrade gave REPIN 1 and BROKEN 0, the lock and ledger came back byte-identical to the committed state, and the bundle hash equalled earlier runs. In a browser: markers present, runtime phase `done`, 0 console errors.
- Against CRM `develop` (`1284fa2d4`), upgrade gave BROKEN 2 (one entry's target file no longer exists because Leads moved to a generic page). That is the first real broken case, and its hand port has **not** been done.

## Behaviour of a failing build inside `bench update`

Observed on a disposable bench:

- A failing wrapper build makes `bench update` exit 1 **after** migrate, skip the reload, and leave `maintenance_mode` and `pause_scheduler` set to 1. Logins return 503. Runbook: `bench set-config -g maintenance_mode 0` and `pause_scheduler 0`, then fix or fall back.
- With the failure policy `stock`, the build applies a fallback (removes the wrapper's `www/crm.html` so stock CRM serves).
- A memory gate refusing the build inside `bench update` was seen every time on a small host. The gate now also applies the failure policy when the recorded CRM commit differs from the current one, so a stale bundle is not left live against a migrated backend.

## Fallback design (decided and implemented, with gaps)

Rule: **the served bundle is the single signal.** When the custom bundle is not served, the runtime drops to a declared stock-safe subset. "Full stock" is a separate explicit command.

1. **Bundle marker.** The build writes `window.__CRMC_BUNDLE__ = {crm_version, crm_sha, lock_sha}` into the wrapper's `crm.html`. Stock `crm.html` never has it.
2. **Loader rule.** Marker present and its `crm_version` equals the backend's CRM version: load the full payload. This replaces a manual version bump in the config row (which stays as an optional override). Marker absent, mismatched, or the version unreadable (fail closed): phase `fallback-stock`, and only payload modules tagged `stock_safe: true` run, with no CSS and no DOM, vnode, fetch or Ctrl+K hooks. System Managers see a banner "Fallback: stock CRM, N extensions paused".
3. **Policy `stock` exits 0 inside a build.** It falls back, prints a loud warning, records a marker file, and exits 0, so `bench update` finishes its reload and resets maintenance mode. Policy `stale` and a strict mode keep a non-zero exit.
4. **Full stock is explicit.** A `fallback --full` command removes the wrapper page and sets the config row to `enabled:false` (the kill switch that survives `migrate`). A status command reports both layers.
5. **Doctor.** Warns on an active fallback, a missing or mismatched marker, an override that differs from the installed CRM, and a disabled config row.

Apply lock: the prototype's apply step takes `flock(LOCK_EX|LOCK_NB)` on a persistent lock file. The kernel releases it if the holder dies, so no staleness heuristic is needed. This replaced a check-then-unlink takeover that had a race.

Implementation tests: 38 vitest tests and 43 Python tests passed after the change. One real build ran on a disposable bench with the marker found in the served page source.

## Not verified here

See [08](08-verification-status.md). In particular: the new loader was not run in a browser; `bench update` success and drift paths with this design were not run; the `--full` command's database step was only simulated; and restoring after `--full` is manual.

## Develop readiness

Run a periodic develop-readiness build. Transforms that only add a button, tab or panel section should be re-expressed as `crm_pages` page files when `crm_pages` reaches your branch. Deep transforms stay in the wrapper. A useful addition we did not build: a check that greps a `crm_pages` app's references (`@/` imports, panel section names, tab names) against a new CRM commit, to catch earlier the runtime error we saw when a section name was missing.
