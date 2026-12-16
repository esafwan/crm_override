# 08. Verification status

What was verified by running it, what was read only, and what was not done. "Disposable bench" means a throwaway Frappe bench created for the test and removed afterwards.

## Verified by a real run

| Area | What ran | Where |
|---|---|---|
| Form Scripts | Header actions, list actions, modals, CSS, sidebar and page tricks, cold-load coverage, kill switches, silent-failure traps (a throwing sibling, the regex trap, the list-row lag). 14 spot checks were re-run in a second review. | Browser, CRM 16.9.0 |
| Loader and fallback | Stub plus payload loader served on a disposable bench; the runtime reached phase `done` with 0 console errors | Browser |
| Wrapper build | Build, byte-identical baseline against the stock build, read-only-sandbox build, markers in the output, serve and browser check, a real 16.7.0 to 16.9.0 upgrade with drift, re-pin and byte-identical lock | Disposable bench |
| `crm_pages` | Record page replacement, layered `record.js` and `list.js`, a new doctype page, panel, tab and timeline overrides, a dialog, CSS, and a 32-commit bump | Browser, CRM `develop` + Frappe `develop` |
| Studio in core | Takeover of `/crm`, rollback, coexistence at its own route, a custom app build, an iframe inside CRM, and the `after_request` injection | Disposable bench |
| Fork | Swap-in, rollback, `--resume`, smoke runner distinguishing fork, broken and stock | Disposable bench |

## Read only (code, not run)

- v1 `crm_override` does not build on `version-16` (static review: missing alias, version skew, missing imports). **No build of this repo was run.**
- Studio internals not marked "ran" in [05](05-studio-in-core.md).
- Production nginx behaviour.
- The `crm_pages` mechanics listed under "Not verified" in [04](04-crm-pages-develop.md).

## Not verified, by area

**Wrapper build and upgrade**

- The hand port of a BROKEN entry. No broken entry occurred on a real upgrade target; against CRM `develop` two entries are broken and were not ported.
- The full unmodified `bench update` success path with the wrapper installed (the memory gate refused every attempt on the test host), and the drift path with the stock policy.
- Restart through a real process manager. Every test sent a reload signal to the web server's master process; `bench update` itself reloads without web here.
- A build of CRM `develop` with a wrapper; service-worker offline behaviour; the stale-bundle window of two service workers.
- Wheel install of the wrapper app; hosted-cloud build environments.
- The new boot-loader and marker design in a browser, and a real database call for `fallback --full`.
- Restoring after `fallback --full` is manual.

**Runtime layer**

- Production nginx headers and `/files` caching; the desk recovery UI on a site with a completed setup wizard; restricted roles (Sales User) for custom pages and modals; dark mode and mobile for modals; whether class `this.actions` renders on Organization; the exact cache layer behind the list-row lag; survival of the fragile hooks against the next 16.x release.

**`crm_pages`**: see [04](04-crm-pages-develop.md).

**Studio**: see [05](05-studio-in-core.md).

**Fork**

- Uninstall on a real add-on with database objects; swap-in from a networked fork; hosted CI; `get-app --overwrite`; the raw data behind the conflict-rate numbers was not retained, so those numbers were not re-run; the legal review.

**Environment**

- A small host (about 4 GB available memory with full swap) blocked several proofs, because a second SPA build needs about 2 GB and the wrapper's gate needs more. An attempt to run the memory-heavy proofs on a shared remote test server did not start: the queue was full and free disk was about 2 GB. No proof was closed by that attempt, and nothing was built there.
- A pilot host needs about 6 GB of available memory before `bench update`.

## Readiness summary

| Deliverable | Verdict | Conditions |
|---|---|---|
| Wrapper build pilot on one non-production site | Go | A host with about 6 GB available; policy `stock`; one successful build so the commit is recorded; a backup before each `bench update`; port the first broken entry by hand on a branch |
| Fork, staged swap and rollback on a disposable or staging bench | Go | |
| Fork on a production site | No-go | A real add-on through uninstall; a swap-in from a networked fork; smoke wired into nightly CI; memory headroom |
