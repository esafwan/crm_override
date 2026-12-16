# 05. Frappe Studio in core

Frappe Studio, a visual app builder, was merged into Frappe core in November 2026 (the standalone repository is archived). We analysed it against CRM customization and ran it on a disposable bench (Frappe 16.65.0, CRM 16.9.0).

## Short answer

Studio builds **its own separate Vue app at its own top-level route**. It has no hook, slot or registry to extend another single-page app. It cannot add a page, route, sidebar item, button or CSS **inside** CRM's `/crm`. It touches `/crm` in only three ways:

1. **Take over all of `/crm`** (a Studio App with `route = "crm"` wins over CRM's page). This replaces CRM; it does not extend it.
2. **Run next to CRM** at its own route (for example `/crm-tools`), same site and session, same frappe-ui family.
3. **Be iframed into a CRM page** by one of the other layers.

Studio does not change the recommendation. It adds one option: a companion app for net-new screens that need no CRM components, state or shell.

## What it is

- A Python package in Frappe core plus an editor and runtime frontend with its own `package.json`.
- Doctypes: Studio App, Page, Component and related. System Manager and a **Studio User** role can write.
- Two kinds of apps: **custom (database) apps** (`.js`, `.json`, `.css` only, editable on any site) and **standard apps** (files in git, `.vue` and `.ts` allowed, editable only in developer mode).
- Each app is a whole document with its own Vue instance, router and frappe-ui copy. It is not an embeddable widget; there is no custom-element mode.
- Studio's shared libraries (Vue, router, Pinia, frappe-ui) are forced to Studio's own copies, so importing CRM's `.vue` files is not supported.
- CRM does not use Studio. Other Frappe apps use it for customer-facing portals.
- The only extension hook is one that gives boot data to a single Studio app.

## What we ran

| # | Test | Observed |
|---|---|---|
| R1 | Baseline `/crm` | 200, CRM assets present |
| R2 | Insert a Studio App with route `crm` and two published pages | Accepted with no warning |
| R3 | Load `/crm`, `/crm/leads/view/list`, `/crm/deals` | All served by Studio with zero CRM assets. CRM is gone from every `/crm/*` URL, including pages the Studio app does not define |
| R4 | Failure behaviour | A Studio-side error at the colliding route returned HTTP 500 on every `/crm/*` URL. The trigger was a bench-config quirk (a string-valued port setting), but it shows the blast radius |
| R5 | Rollback: delete the Studio App | `/crm` returned to CRM on the next request, no restart |
| R6 | Studio App with route `crm-tools` | Served at `/crm-tools`; `/crm` stays CRM. Coexistence works |
| R7 | Build a custom app | 15.6 s, peak 842 MB, 2.4 MB output. A CRM wrapper build is 30 to 50 s and about 2.1 GB |
| R8 | iframe the Studio app inside a live CRM document | Loaded, same session. No frame-blocking header on the dev server; production headers were not checked |
| R9 | Side finding, below | See below |

Screenshots of the takeover and iframe tests were skipped because they show a demo page with a hostname in the image.

## Capabilities against the comparison columns

| Column | Studio |
|---|---|
| CSS, JS, buttons, modal, search, Kanban/Home/Dashboard | **N** inside `/crm` |
| Sidebar, new page and route | **N** under `/crm`; **Y** as a separate app at its own route (cold deep links work) |
| Deep structural change | **N** (whole-app takeover only) |
| Upgrade survival | Good for its own app: it uses CRM's REST APIs only, never CRM source. A CRM rename of a field or method fails silently |
| Failure and rollback | Contained to its route, unless the route collides with a real app. Rollback is instant by unpublish or delete |
| Security | A Studio User can create apps and **choose any route**, including `crm`, with no reserved-route check. Treat Studio User as an admin role |

## Where it fits in the layer order

Layers: built-ins, then the runtime layer, then **an optional Studio companion app** for a net-new screen (a portal, a report, a wizard, an internal tool over CRM data), then the wrapper build, then `crm_pages` as the target, then a fork for a branded distribution.

Rules if you use it: pick a route that never equals an installed app's route; keep Studio User limited to System Managers; for anything you keep, prefer a standard app exported into a git-tracked app over a database app. Never use `route = "crm"` as a customization.

## Side finding: an `after_request` hook can inject into `/crm`

Not Studio itself, but found while reading core: Frappe core already rewrites CRM's `/crm` HTML on every request to add a launcher script, through an `after_request` hook. A throwaway app doing the same with a 10-line hook put a `<style>` and a `<script>` into the `<head>` of `/crm`, `/crm/leads/view/kanban` and `/crm/dashboard`. On a cold load in a browser it ran before CRM booted, and CRM booted normally.

- This changes one rating: the runtime layer can load its boot loader and CSS on **every** `/crm` URL, including Home, Dashboard and Kanban, without a flash and without a stub row as the cold entry. An earlier test of `app_include_css` had rated this "not possible".
- Limits: it is a hook, not mount points; changing Kanban or Dashboard UI still needs DOM tricks. It is server code in your own app, so it ships with a normal deploy, survives migrate and can carry a kill switch. It must only touch successful `text/html` GET responses on `/crm`, be idempotent and keep `Content-Length` correct.
- Not verified: the service-worker path and production nginx.

## Not run

The Studio editor UI; standard (exported) apps and `bench build` with a failing standard app; `bench migrate` rebuilding custom apps; real-time sockets inside a Studio app; production nginx; permissions for restricted roles; the service-worker interaction with the injection hook. Tests were run as Administrator (and as Guest for one redirect). Statements not marked as run come from reading code.
