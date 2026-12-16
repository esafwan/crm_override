# Customizing Frappe UI apps (Frappe CRM): v1 and v2

This repository started as a small example of overriding a Frappe UI based app (Frappe CRM) from a separate app. The v2 branch keeps that example and adds what we learned in December 2026 when we tested how well the idea holds up against current Frappe CRM, and what to do instead.

- [v1 (original) approach](#v1-original-approach): copy, overlay, build.
- [v2: why copy + overlay is no longer the best way](#v2-why-copy--overlay-is-no-longer-the-best-way)
- [Recommended: a layered approach](#recommended-a-layered-approach)
- [Comparison table](#comparison-table)
- [Limitations and what is not verified](#limitations-and-what-is-not-verified)
- [Docs](#docs)

Target versions: Frappe CRM `version-16` (16.9.0) on Frappe 16. Where CRM `develop` is mentioned it is called out explicitly.

## v1 (original) approach

The original demo shows how to add a new page (a YouTube embed) and a sidebar link to Frappe CRM from a custom app, without editing the CRM app. Video: https://www.youtube.com/watch?v=OKrGJa2NnIs

The idea, in three steps:

1. **Copy.** At build time `frontend/custom-build.js` copies CRM's `frontend/src` into the override app.
2. **Overlay.** It then copies the override app's `src_override/` on top, so files you changed replace the originals and new files are added.
3. **Build.** It runs `yarn install` and a Vite build in the override app, and the output is served as `/crm` by the override app.

Files of the demo: `src_override/` (a replaced router, a replaced sidebar, a new `Video.vue` page), `frontend/custom-build.js`, `vite.config.js`, `package.json`.

Install, as in the original:

```bash
bench get-app https://github.com/esafwan/crm_override.git
bench --site your-site-name install-app crm_override
cd apps/crm_override/frontend && yarn && yarn build
bench start
```

The original README is kept as-is in [docs/v1-original-README.md](docs/v1-original-README.md). The v1 code is unchanged on this branch.

## v2: why copy + overlay is no longer the best way

We reviewed this repo against CRM `version-16` as of December 2026. The review was by code reading and by replaying upstream history against the overlay approach. **No build of this repo was run**, so "does not build" below is a static finding.

- **It does not resolve against current CRM.** Current CRM source imports `@framework/ui` 68 times, an alias this repo's Vite config does not declare. The repo pins frappe-ui `^0.1.66` and Vite 4; CRM now pins frappe-ui `1.0.0-rc.2` and Vite 8. Several files the overlay imports no longer exist upstream. A build would fail at import resolution.
- **When it does build, it drifts silently.** Whole-file replacement of hot files (the router and the sidebar are among the most-changed files upstream) discards every upstream change to them. The repo records no upstream version and checks no hashes. In a replay of 58 upstream changes, whole-file overlay stayed correct in 13 and shipped stale code, with no warning, in 45. The 13 were cases where upstream had not touched the file.
- **It copies only `src/`.** `package.json`, Vite config, Tailwind config and the lockfile drift independently, and a second install in another app recreates dependency-duplication problems that CRM's own config works around.
- **`/crm` is won by install order.** Frappe resolves www pages from the last installed app, so uninstalling or reordering silently brings stock CRM back. There is no declared override.
- **Its forked boot page lost a permission check.** The copied `www/crm.py` is a 2024 snapshot without the `check_app_permission()` gate that upstream has. API permissions are still enforced server side; the page shell is what lost the gate.
- **Build output is committed.** Roughly 23 MB of built assets and a full copy of upstream `src/` are in git.
- **No `bench build` hook.** There is no `[tool.bench.assets]` entry, so `bench build` does not build the SPA.

What stays valid from v1: **a separate app owns the customization and nothing is written into the CRM app.** The v2 approach keeps that principle and replaces the copy-and-replace mechanics.

Details: [docs/01-comparison.md](docs/01-comparison.md).

## Recommended: a layered approach

Use the cheapest layer that can do the job, and move up only when you must.

| Layer | Use it for | Do not use it for |
|---|---|---|
| **1. Built-ins** (Custom Field, Property Setter, Fields Layout, View Settings, quick-filter config, Python hooks, Form Script rows shipped as fixtures) | Fields, layout, validation, statuses, server logic, quick filters | UI that does not exist in CRM |
| **2. Runtime layer** (CRM Form Script rows: a tiny stub plus a payload stored in disabled rows, with a loader that has kill switches and a version guard) | Header actions and modals on record pages, list and bulk actions, cosmetic CSS, quick prototypes, config without a deploy | Anything that must work on a cold load of Home, Dashboard or Kanban, or on its own URL; secrets |
| **3. Wrapper build** (a separate app that builds CRM's own frontend with a pinned overlay and structural transforms) | New routes with real deep links, sidebar entries, Home/Dashboard/Kanban changes, global CSS without a flash, edits inside upstream components | Small tweaks layers 1 and 2 already cover (each build is 30 to 50 s and about 2 GB of memory) |
| **Target: upstream `crm_pages`** (CRM `develop`) | The long-term home for record/list page customizations | Not available in `version-16` |
| **Optional: Frappe Studio app** | A net-new screen at its own URL, next to CRM, with no CRM build | Changing anything inside `/crm` |
| **Special case: maintained fork** | A branded, supported distribution of CRM | The default choice |

Decision rule for each requirement:

1. Data or config? Layer 1.
2. Lives on a record page, list page or modal, and the hook is rated stable? Layer 2.
3. Needs cold-load coverage, its own URL, a Kanban/Home/Dashboard change, global CSS or an edit inside an upstream component? Layer 3.
4. Fork only if you are shipping a branded product and will own upstream sync.

A runtime-layer feature rated fragile may go to production only behind the kill switch and the version guard, and should be scheduled to move to layer 3 or `crm_pages`.

In layer 3, upstream files are changed in this order of preference: a new file (no upstream conflict), then a structural transform with an exact anchor count of 1 pinned in a lock file, and only as a last resort a whole-file replacement of a leaf component whose upstream hash is pinned so any upstream change fails the build.

Details: [docs/02-form-scripts-and-loader.md](docs/02-form-scripts-and-loader.md), [docs/03-wrapper-build.md](docs/03-wrapper-build.md), [docs/06-upgrade-ledger-and-heal.md](docs/06-upgrade-ledger-and-heal.md).

## Comparison table

Legend: **Y** works and is stable. **F** works but is fragile (depends on internals, or has no cold load or deep link). **N** not possible. **?** not evaluated. Target: CRM `version-16` (16.9.0) unless stated.

| Approach | CSS | Record/list actions | Sidebar + new route | Kanban / Home / Dashboard | Inner component edits | Upgrade survival | Failure mode | Maintenance | Run in a real browser? |
|---|---|---|---|---|---|---|---|---|---|
| v1 copy + overlay | Y* | Y* | Y* | Y* | Y* | Worst: 13 of 58 replays correct, 45 stale with no warning | Silent | High | No (static review). *Would work only if it built. |
| Form Scripts (runtime) | F (flash on cold load) | Y | F (no cold deep link) | N | N | Engine stable; fragile hooks fail silently | Silent | Low | Yes |
| Form Scripts + DB loader | as above | Y | F | N | N | Version guard pauses payload | Guarded; kill switches | Low to medium | Yes |
| Wrapper build | Y | Y | Y | Y | Y | Best measured: structural transforms matched 56 of 58 replays; a real 16.7.0 to 16.9.0 upgrade was detected and re-pinned with 0 broken | Loud (build blocked) | Medium (second SPA build) | Yes, with gaps |
| Maintained fork | Y | F/Y | Y | needs a new touch point each | Y, but grows conflict surface | About 11.5% weekly merge conflict rate (small sample) | Loud merges; rollback leaves residue | Highest | Partial |
| Upstream `crm_pages` (`develop`) | Partial (per page) | Y | Replace pages; new sidebar row needs a Custom Sidebar row | Not covered | Extension points only | Best by design | Console error on clash; `?standard=1` shows stock | Lowest once available | Yes, on `develop` only |
| Studio app (core) | N in `/crm` | N in `/crm` | Own app at its own route | N in `/crm` | N | Good (API-only coupling) | Contained to its route | Low to medium | Partly |
| Built-ins only | N in `/crm` | Server side only | N | N | N | Best | Trivial | Lowest | Partly |
| **Combined (layers 1 + 2 + 3)** | Y | Y | Y | Y | Y | Loud lock for structure, guarded runtime | Loud build, runtime kill switch | Medium | Yes, with the gaps in [docs/08](docs/08-verification-status.md) |

The full per-column table with evidence is in [docs/01-comparison.md](docs/01-comparison.md).

## When the alternatives are right

- **Form Scripts alone:** a prototype, or a single-admin site with no build pipeline.
- **Built-ins alone:** nothing in the UI has to change.
- **Wrapper build:** anything that must live inside CRM's single-page app.
- **`crm_pages`:** once CRM ships it in the branch you run (it is `develop` only today, and `develop` needs a newer Frappe than `version-16`).
- **Fork:** a branded commercial distribution of CRM. See [docs/07-fork-option.md](docs/07-fork-option.md). CRM is AGPLv3, so a fork stays open source, and anyone running it must be offered its source.

## Limitations and what is not verified

This is research output, not a finished product. Read [docs/08-verification-status.md](docs/08-verification-status.md) for the full list. The short version:

- The wrapper build and the runtime layer were run on disposable benches against CRM 16.9.0. The wrapper app described here is a reference design from our tests; it is not published in this repo.
- **Not run:** the hand-port of an entry the upgrade tool reports as broken; the full unmodified `bench update` success path with the wrapper installed; restart through a real process manager; offline/service-worker behaviour; production nginx headers and caching; restricted roles (Sales User) for custom pages and modals; mobile and dark mode.
- The memory needed for the second SPA build (about 2 GB peak, a 4 GB gate) blocked several attempts on a small host. An attempt to close those proofs on a remote test server did not run because the server was busy and short on disk.
- `crm_pages` was tested only on CRM `develop` with a newer Frappe. It cannot be used from `version-16`, and a backport is not a cherry-pick.
- Frappe Studio: the editor UI, exported (standard) apps, rebuild on `bench migrate`, production nginx and restricted roles were not run.
- Fork: the 11.5% conflict rate is from 26 independent samples, the swap/rollback was run on a disposable bench only, and a real add-on with database objects has not been through uninstall.
- Licence points are our reading of AGPLv3 and are not legal advice.

## Docs

| File | Content |
|---|---|
| [docs/01-comparison.md](docs/01-comparison.md) | Full comparison, pros and cons, recommendation |
| [docs/02-form-scripts-and-loader.md](docs/02-form-scripts-and-loader.md) | What CRM Form Scripts can and cannot do, and a robust loader design |
| [docs/03-wrapper-build.md](docs/03-wrapper-build.md) | The wrapper build: config changes, measurements, transforms |
| [docs/04-crm-pages-develop.md](docs/04-crm-pages-develop.md) | Upstream `crm_pages` on CRM `develop`: how it works and what was tested |
| [docs/05-studio-in-core.md](docs/05-studio-in-core.md) | Frappe Studio in core and CRM |
| [docs/06-upgrade-ledger-and-heal.md](docs/06-upgrade-ledger-and-heal.md) | Pinning, drift detection, upgrade flow, fallback design |
| [docs/07-fork-option.md](docs/07-fork-option.md) | A branded fork: feasibility, licence-accurate wording, sync plan |
| [docs/08-verification-status.md](docs/08-verification-status.md) | What was verified by running it, and what was not |
| [docs/v1-original-README.md](docs/v1-original-README.md) | The original README |
| [docs/screenshots/](docs/screenshots/) | Screenshots from the `crm_pages` tests |
