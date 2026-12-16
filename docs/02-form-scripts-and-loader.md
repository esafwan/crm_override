# 02. Form Scripts and a robust loader

CRM has a built-in runtime layer: **CRM Form Script** rows hold JavaScript (and a list variant) that CRM runs on record and list pages. It needs no build and no deploy. This page records what it can and cannot do on CRM 16.9.0, and a loader design that makes it safe to use in production. Everything here was exercised in a real browser on a disposable bench unless marked otherwise.

## Capability matrix

Ratings: **works** is stable and uses documented hooks or the plain DOM. **works-fragile** works live but depends on internals, minified shapes or coverage tricks. **not possible** cannot be done from scripts alone.

| Capability | Rating | Key limit |
|---|---|---|
| Header actions, statuses and field setters on Lead and Deal records (class engine) | works | One bad `onLoad` silently kills its sibling scripts' `onLoad`. A regex trap (below). |
| Header actions on Contact (and probably Organization) | works, legacy `setupForm` only | Class `this.actions` is ignored on Contact. Top-level code runs twice. Organization is not verified. |
| List header and bulk actions; filtering through `list.params` and `list.reload()` | works | Lost on reload, not saved in views, not on Kanban. Enabling or disabling a list row lags one reload. |
| Modals: `$dialog`, `formDialog`, `html` dialog, toast | works (record pages) | `html` dialogs are raw `v-html` (event handlers run). |
| Custom Vue modal with frappe-ui components | works-fragile | Depends on the modulepreload Vue chunk and 9 globally registered components. |
| CSS injection (style tag, design tokens) | works (cosmetic) | A 0.2 to 0.5 s unstyled flash on a cold record load. Cold Home, Dashboard, lists and Kanban are unstyled until a trigger page runs. |
| Load JS or CSS from a database record (disabled rows, blob import) | works | Readable by every Sales User, so no secrets. |
| Load JS or CSS from a public File URL | works-fragile | Worked through the test proxy only; production nginx behaviour not verified. |
| Run on any page after the first trigger (`router.afterEach` plus one MutationObserver) | works-fragile | Needs a cold entry through a doctype that has a stub row. |
| Cold-load coverage of Home, Dashboard, Notifications, Kanban, Settings | **not possible** | No script runs there. This is the hard ceiling of the runtime layer. |
| New full page (route, render-function component, live data) | works-fragile | Reachable only through SPA navigation or a carrier URL. |
| Cold deep link or reload on the page's own URL | **not possible** | Lands on CRM's Invalid Page, where no script runs. |
| Sidebar item | works-fragile | Depends on `data-slot` markup and component shapes. On mobile it appears only after the drawer opens. |
| Driving stock filters from a script | works-fragile | Walks the Vue vnode tree. Writes a persistent View Settings row with absolute dates. |
| Extra record search hits (wrap `window.fetch`) | works-fragile, high blast radius | A throw in the wrapper breaks stock search. |
| Replace the search box (Ctrl+K capture) | works-fragile | Global once installed; it leaked to other routes. |
| Quick-filter configuration (`crm.api.doc.update_quick_filters`) | works (it is config) | Global, server side, manager only. |
| Kanban customization of any kind | **not possible** | Kanban runs neither Form nor List scripts. |
| Pre-boot or global CSS hook (`app_include_css`) | **not possible** by that route | `crm.html` is a standalone page. A server-side `after_request` hook was later shown to work; see [05](05-studio-in-core.md). |

## Things worth knowing

- Template strings compile in custom modals, because another bundle (vuedraggable) carries the Vue compiler. Render functions are still the safe path.
- There is no Content Security Policy at all on `/crm` on the dev server. Production nginx headers were not checked.
- Every Sales User can read all script text, including disabled rows used as a code store.
- **Regex trap.** CRM finds the controller class in a script with a regex after stripping `//` comments. A one-line `const u="https://x"; class CRMLead{...}` is silently ignored, because everything after `https:` counts as a comment. There is no console error.
- A throwing `onLoad` suppresses sibling scripts' `onLoad` with no UI message.

## Robust loader design

Verified in F-series live runs on a disposable bench.

1. **Stub rows only.** Each enabled row is a tiny stub: a small SDK, a boot loader and one class (or one `setupList`). Rules: the `class` keyword appears first; no `//` or URL on the class line; the word "class " never appears inside strings; put a stub on the Form and List rows of each doctype you need as a cold entry.
2. **Payload in disabled rows.** Rows sharing a name prefix with `enabled=0` hold a config JSON, an ES module and CSS. They are fetched in one REST call and CRM never executes them.
3. **Exception handling.** Wrap every step (fetch, guard, CSS, blob `import()`, `default(sdk)`) so the stub never throws into CRM. Never let `onLoad` throw. Wrap every `onClick` with try/catch plus a toast. Use idempotent guards (one style id, one observer, a run counter). No busy loops at top level.
4. **Kill switches, in order of reach.** (a) `?safe=1`, copied to sessionStorage so it survives SPA navigation, with `?safe=0` to clear it; (b) a localStorage flag; (c) a config row `{"enabled": false}` fetched live, the fastest global kill; (d) version guards on the entry chunk name, the app version and the CRM version; (e) disabling the stub rows (next load for Form rows, one extra reload for List rows).
5. **Admin banner and observability.** Show System Managers "Custom extensions active: N, vue X, errors N". Expose a `report()` function with versions, errors and the census.
6. **Recovery.** First line: set the config row to `enabled:false` or disable a stub row over REST. Second: the Desk list of Form Scripts (this needs a completed setup wizard). Last: a `bench console` call. Users can self-recover with `?safe=1`.
7. **Security rules.** Writes are System Manager only. Calls run with the viewer's permissions. The payload is world-readable to Sales Users, so it holds no secrets. Do not wrap global paths (fetch, Ctrl+K) unless the feature needs it, and scope them by route.

### Illustrative stub

A minimal shape of the safe wrapper (shortened; not the full SDK):

```js
(function () {
  const zz = (window.__zz ||= { errors: [] });
  if (zz.safe) return; // already installed
  zz.err = (name, e) => { zz.errors.push({ name, e: String((e && e.stack) || e).slice(0, 300) }); console.warn('[zz]', name, e); };
  zz.safe = (name, fn) => { try { return fn(); } catch (e) { zz.err(name, e); } };
  zz.killed = () => {
    try { return /[?&]safe=1\b/.test(location.search) || localStorage.getItem('zz-safe') === '1' || sessionStorage.getItem('zz-safe') === '1'; }
    catch (_) { return /[?&]safe=1\b/.test(location.search); }
  };
  if (zz.killed()) { zz.safe = null; return; }
  zz.css = (id, text) => zz.safe('css:' + id, () => {
    let s = document.getElementById(id);
    if (!s) { s = document.createElement('style'); s.id = id; document.head.append(s); }
    if (s.textContent !== text) s.textContent = text;
  });
})();
```

## Verdict

Use this layer for record and list actions, modals, cosmetic CSS, prototypes and config without a deploy. It is the wrong layer for anything that needs a cold load, its own URL, Kanban, Home or Dashboard, or secrets. A feature rated "works-fragile" may ship only behind the config kill switch and the version guard, and should be scheduled to move to the wrapper build or `crm_pages`.

Corrections worth carrying: ship Form Script fixtures with `is_standard=1` (user edits of standard rows are then blocked outside developer mode); the desk v2 `page.*` API mapping refers to an API that exists only on an unmerged Frappe branch, so treat it as a direction, not a contract; in end-to-end tests assert a positive per-row marker rather than the absence of an error message, because the silent failures above produce no error.
