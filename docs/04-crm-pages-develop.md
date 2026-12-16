# 04. Upstream `crm_pages` on CRM `develop`

CRM `develop` (tested at commit `1284fa2d4`, version 2.0.0-dev) ships a first-party, cross-app, build-time extension layer. Each Frappe app may carry a `crm_pages/` folder that CRM's single build collects. This is the maintainers' direction and the target to migrate to. **It is not in `version-16`.**

## What it adds, by upstream change

| Upstream change | What it adds |
|---|---|
| #3732 | A page extension API for record and list pages: header, tabs, tab order, panel sections, columns, row actions, bulk actions, create |
| #4055 | A `virtual:app-pages` build plugin: CRM's build collects every bench app's `crm_pages/` folder (`record.js`, `list.js`, `views.json`, `commands.js`); only installed apps count on a site |
| #4184 | An app's `views.json` can replace any doctype's record page, list page or dialog body with its own Vue page. A clash logs one console error, `?standard=1` shows the stock page, and a checker refuses bad keys |

## How it works

1. **Where files live.** `apps/<app>/<app>/crm_pages/`, with `commands.js` and `doctypes/<doctype_slug>/{record,list,kanban,cards}.js`, `views.json`, `layouts.json` and `pages/<name>.js`.
2. **Build-time collection.** CRM's build scans the other apps' `crm_pages` folders and emits a virtual module. The module is computed at build time, so an app added later is absent until CRM is built again. Tailwind is told to scan those folders.
3. **Runtime layering.** CRM's own files load first, then each other app's in layer order (the doctype's owner app first); a later layer wins on a conflict. Site rows (CRM Form Script) run after bundled files.
4. **`views.json` merging.** A later layer replaces a key; `tabs` and `panelSections` merge by name.
5. **Page replacement.** A page file is one line, `export default { component: () => import('./X.vue'), title }`. A missing page file or a failed load falls back to the standard page with a console error.
6. **Routes are not extensible.** The router is a fixed list; only two catch-all routes serve any doctype. A "new page" is therefore a doctype's generic list or record route with a replacement page.
7. **Sidebar is not in `crm_pages`.** It is a Frappe `Sidebar` plus `Custom Sidebar` layers. A doctype row can carry a `goTo` key from `views.json`.
8. **Checker.** A Python and JS checker refuses a bad page name, `"dialog"` outside `record`, a `body` without a dialog, and a name with no file.
9. **Desk v2 mapping.** Upstream docs map `views.json` to a future `pages.json`, and `record.js`/`list.js` to per-doctype frontend folders. Expect the file layout to move.

## What we tested (real browser, disposable bench)

A small test app added a DocType and a set of page files. All results are from a real browser session on CRM `develop` with Frappe 17.0.0-dev.

| # | What | Result |
|---|---|---|
| 1 | Replace the Lead record page | Draws a Vue page inside CRM's shell and sidebar, URL unchanged |
| 2 | `?standard=1` | Standard page returns, with the app's layered `record.js` applied: a header button, and a new tab |
| 3 | New page and route | A new DocType's list route draws a custom board |
| 4 | New sidebar item | Required writing a site-level Custom Sidebar row through an API call. A declarative app-shipped row was not found |
| 5 | Component overrides at extension points | Details tab body replaced, a panel section replaced by name, a timeline row for notes replaced. The console still logs three misleading "has no effect" warnings while the effect is visible |
| 6 | Modal | `page.dialog.form(...)` opens a modal from a header button |
| 7 | CSS | `import './x.css'` in `record.js` applies, but only on pages of that doctype (it loads with that chunk), not globally |
| 8 | List page layering | A `list.js` header button appears on the stock Leads list |

Screenshots (no private data; sample records only):

| New list page and sidebar item | Panel section and timeline row overrides |
|---|---|
| ![A custom list page at its own route with a new sidebar item](screenshots/crm-pages-new-list-page-and-sidebar-item.png) | ![A replaced panel section and a replaced timeline row on a record page, with layered header buttons](screenshots/crm-pages-panel-section-and-timeline-row-override.png) |

## Build numbers

`bench build --app crm` on develop: 40.9 s stock; 32.6 to 34.9 s with the test app; peak process-tree memory 2.8 to 3.0 GB. The build clones a pinned tag of a WhatsApp UI repository into a cache folder the first time, so it needs network once.

## What survives a CRM bump

The test app was moved from the commit that added page replacement to `1284fa2d4` (32 commits) and rebuilt each time. Files (`views.json`, page files, `record.js`, `list.js`) kept working. What can break is the internal names a script refers to (a panel section name exists only since layouts moved into files), CRM helper imports through the `@/` alias, and frappe-ui or Tailwind versions. A bump needs a CRM rebuild, not an app rebuild: the app's files are compiled into CRM's bundle. There is no lock, pin or drift report for an app's references; the guard is the runtime console error.

## Coverage against the wrapper build

| Capability | `crm_pages` | Wrapper build |
|---|---|---|
| CSS | Partial: per page chunk, no global hook | Global |
| Buttons and placements | Yes: header, tabs, panels, quick actions, list header/row/bulk/columns | Any position |
| Sidebar | Not by `crm_pages`; a Custom Sidebar data row plus `goTo` | Edit the sidebar component |
| New route | Only a doctype's generic route with a replaced page | Real routes |
| Modal | Yes | Yes |
| Search / filter replacement | Not covered (server-side `get_list` hooks narrow rows; not tested) | Component transform |
| Kanban | Card settings only; the board is replaceable only through the whole list page | Component transform |
| Home / Dashboard | Not covered (fixed routes) | Overlay replace |
| Deep edit inside a built-in component | Not covered | Yes |

## What this means for `version-16` users

- Develop CRM requires Frappe `>=16.63.0` and the Frappe UI build with `FlowChat`, which first appears in Frappe `develop` (17.0.0-dev) and not in `version-16`. The earlier "develop does not build" finding was only the Frappe version: with Frappe `develop` the develop build passes.
- Moving means a new bench plus a data migration. Develop CRM is 6,676 commits and 1,795 files ahead of `version-16`.
- A backport is not feasible as a cherry-pick. The mechanism sits on the generic record and list pages and the class-controller runtime; `version-16` still has hand-built Lead and Deal pages. We estimate weeks of work and did not attempt it.
- So for `version-16` the wrapper build is the workable route; on `develop`, use `crm_pages`.

## Not verified

- A real `bench update` of a `crm_pages` app, and the stale window between installing an app and rebuilding CRM.
- A clash of two apps naming the same page; a missing page file; a failing component.
- Row actions, bulk actions, column badges, `kanban.js`, `cards.js`, palette commands, the `goTo` key, dialog body replacement, quick actions, shortcuts.
- A declarative way for an app to ship a sidebar row.
- Combining `crm_pages` with the wrapper build.
- Frappe `version-16` with CRM `develop` (static check only).
- Permissions per role, multiple sites on one bench, mobile layout, offline behaviour.
