# 01. Comparison of ways to customize Frappe CRM

Target: Frappe CRM `version-16` (16.9.0, Vue 3.5.32) on Frappe 16 unless a row says otherwise. Research date: December 2026.

**Legend.** **Y** works and is stable. **F** works but is fragile (depends on internals, or has no cold load or deep link). **N** not possible. **?** not evaluated or unverified.

## Approaches

- **a. v1 copy + overlay**: copy CRM `src`, overlay your files, run your own install and build.
- **b. Form Scripts**: CRM's own runtime, admin-only JavaScript and CSS stored as database rows.
- **c. Form Scripts + DB loader**: b, plus a small stub row that loads a payload from disabled rows, with kill switches and version guards.
- **d. Wrapper build**: a separate Frappe app that builds CRM's own frontend with a resolver overlay and structural (AST) transforms, pinned by a lock file.
- **e. Maintained fork**: a branch of CRM with a small registry and a few touch points, merged from upstream regularly.
- **f. Upstream `crm_pages` / `views.json`** (CRM `develop`): a build-time extension layer for apps.
- **g. Frappe Studio in core**: a visual app builder that ships inside Frappe.
- **h. Plain built-ins**: Custom Field, Property Setter, Fields Layout, Python hooks, desk Client Script.
- **i. Combined**: d + c, with each requirement placed on the cheapest layer that can do it.

## Capability and risk matrix

| Approach | CSS | JS behaviour | Buttons / placements | Sidebar + new page + route | Modal | Search / filter replace | Kanban / Home / Dashboard | Deep structural change |
|---|---|---|---|---|---|---|---|---|
| a | Y* | Y* | Y* | Y* | Y* | Y* | Y* | Y* |
| b | F (flash of unstyled content; cold Home/Dashboard/Kanban unstyled) | Y on record and list pages | Y on record header and list/bulk actions (Contact and Organization need the legacy `setupForm`) | F (DOM or vnode tricks; no cold deep link) | Y on record pages | F | N (no script runs there) | N |
| c | as b | as b, plus a module payload | as b | as b | as b, plus a Vue modal (F) | as b | N | N |
| d | Y (no flash, global) | Y | Y | Y (real routes, cold deep links) | Y | Y | Y | Y |
| e | Y (add-on) | Y | F/Y (only at registry points) | Y (4 touch points) | Y | needs a new touch point | needs a new touch point | Y in principle; each deep edit grows the conflict surface |
| f | ? | Y | Y | Page replacement Y; new sidebar route ? | Y | ? | not covered | Whole-page replace only |
| g | N in `/crm` | N in `/crm` | N in `/crm` | N under `/crm`; Y as a separate app at its own route | N in `/crm` | N in `/crm` | N in `/crm` | N |
| h | N in `/crm` | server side only | N (except `standard_dropdown_items`, quick-filter config) | N | N | quick-filter config only | N | N |
| i | Y | Y | Y | Y | Y | Y | Y | Y |

`*` for a: would work only if it built; it does not build against current `version-16` (static finding).

| Approach | Upgrade survival | Failure and rollback | Maintenance cost | Security and licence | Verified by a real run |
|---|---|---|---|---|---|
| a | Worst. Whole-file overlay survived 13 of 58 replays; 45 shipped stale code with no warning. No pin. | Silent. Rollback means uninstalling the app (it wins `/crm` only by install order). | High: a second install, a second lockfile, manual diffs | Its forked `www/crm.py` lost `check_app_permission`. Copied CRM source is AGPL. | No. Code read and replay only. |
| b | The engine is stable (7 engine-file commits against 762 in `src`). Fragile hooks fail silently. | Silent. One throwing `onLoad` kills its sibling scripts. Rollback is disabling the row (list rows lag one reload). | Low | System Manager writes; every Sales User can read the code; there is no CSP; `html` dialogs are unsanitised. | Yes |
| c | A version guard pauses the payload. | Wrapped steps; kill order `?safe=1`, then a localStorage flag, then a config row, then guards, then rows. Only the config row survives `migrate`. | Low to medium | as b; the payload is readable by Sales Users, so no secrets | Yes |
| d | Best measured. Structural transforms matched 56 of 58 replays. A real 16.7.0 to 16.9.0 upgrade: drift detected, 1 entry re-pinned, 0 broken, byte-identical lock, same bundle hash. | Loud: the check blocks the build, and an on-fail policy can remove the wrapper page to fall back to stock. Restoring needs a web restart. A failed build inside `bench update` leaves maintenance mode on (see [06](06-upgrade-ledger-and-heal.md)). | Medium: a second SPA build (30 to 50 s, about 2.1 GB peak), a memory gate, broken entries ported by hand | Separate app; its `www/crm.py` delegates so the permission gate is kept. Overlay and transform output is AGPL when conveyed. | Yes, with gaps (see [08](08-verification-status.md)) |
| e | Merges at about 11.5% weekly conflict rate (small sample, not re-run). A deterministic healer handled the replayed conflicts; a smoke test caught semantic drift that a clean text merge missed. | A swap-in and rollback script with state and `--resume`, plus an uninstall script. Rollback leaves residue (tables, columns) without the uninstall script. | Highest: a sync owner, a conflict budget, AGPL source-offer duties | AGPLv3; cannot be closed source; trademark limits on "Frappe" | Partial |
| f | Best by design: an owner-backed contract with a checker | A clash logs a console error; `?standard=1` shows the stock page | Lowest once available | Separate app; same AGPL position | Yes on `develop` (see [04](04-crm-pages-develop.md)). Not in `version-16`. |
| g | Good for its own app (API-only coupling to CRM) | Contained to its route; instant rollback by unpublish or delete. A route collision with `crm` replaces all of CRM. | Low to medium | A Studio User can claim any route: treat it as an admin role | Partly (see [05](05-studio-in-core.md)) |
| h | Best (data and config) | Trivial; a renamed field fails silently | Lowest | Safest | Partial |
| i | d's loud lock for structure; c is guarded but quieter | d's fallback plus the runtime kill switch. In the tested version the fallback was not full stock (stubs kept running); a later design change addresses this ([06](06-upgrade-ledger-and-heal.md)). | Medium | as c + d | Yes, with d's gaps |

## Pros and cons

- **a. v1 copy + overlay.** Pro: total freedom, and nothing is written into CRM. Con: it does not build on `version-16`, ships stale code silently, has no pin, loses the permission gate, and needs a second install. Keep only the idea "a separate app owns it".
- **b. Form Scripts.** Pro: no build, no deploy, upstream-blessed hooks for record and list actions, quick to prototype. Con: silent failures (a throwing sibling, a regex trap in how CRM parses scripts), no coverage of Kanban, Home, Dashboard or cold routes, code readable by all users, a flash of unstyled content.
- **c. Form Scripts + loader.** Pro: everything b has, plus real modules, kill switches, version guards, an admin banner, and config without a deploy. Con: the same ceiling as b.
- **d. Wrapper build.** Pro: full ceiling, loud drift detection, a deterministic lock, reviewed upgrades, a stock fallback, one `node_modules`, CRM untouched. Con: a second SPA build with real memory needs, hand ports for broken entries, and rough edges at the `bench update` boundary.
- **e. Fork.** Pro: one build, a native dev loop, `git bisect`, upstream tests run as they are, and it is the only option for a branded drop-in product. Con: a permanent sync owner, AGPL duties, rollback residue, a growing conflict surface, and it is the least proven.
- **f. `crm_pages`.** Pro: the maintainers' direction, with a checker and no second build. Con: not in the branch most people run, and `develop` needs a newer Frappe.
- **g. Studio.** Pro: net-new screens at their own URL with no CRM build. Con: cannot change anything inside `/crm`.
- **h. Built-ins.** Pro: zero frontend risk, survives every upgrade. Con: cannot change the `/crm` UI beyond fields, layout and config.
- **i. Combined.** Pro: the union of the strengths; each requirement goes to the cheapest layer that can do it. Con: two layers to operate.

## Recommendation: combined, as a strict layer order

1. **h** first: fields, layout, server logic, quick-filter config, Form Script rows shipped as `is_standard=1` fixtures.
2. **c** for record-page and list-page actions, modals and cosmetic CSS, using only the hooks rated stable.
3. **d** for anything needing cold load, its own URL, Kanban/Home/Dashboard, global CSS or inner component edits. Also for anything rated F in c that you intend to keep.
4. **f** as the migration target. Run a periodic develop-readiness build and move transforms into `crm_pages` when it reaches your branch.

When the others are right:

- **e** only for a branded commercial distribution of CRM (a source offer, a sync owner, production only after a real add-on passes the uninstall script).
- **b** alone for a prototype or a single-admin site with no build pipeline.
- **h** alone when nothing in the UI must change.
- **g** as an optional companion for net-new screens (see [05](05-studio-in-core.md)); never with `route = "crm"`.
- **a**: not recommended.

## Why `crm_pages` does not replace the wrapper on `version-16`

CRM `develop` requires Frappe `>=16.63.0` and builds against a Frappe UI package that includes a component only present on Frappe `develop` (17.0.0-dev), not on `version-16`. Develop CRM is thousands of commits ahead of `version-16`, and the mechanism sits on the generic record and list pages, which `version-16` does not have. A backport is not a cherry-pick. For `version-16` the wrapper build is the only workable route to the structural cases; on `develop`, use `crm_pages`. See [04](04-crm-pages-develop.md).
