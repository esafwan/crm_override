# 03. Wrapper build

A separate Frappe app builds CRM's own frontend, with your changes applied at build time, instead of copying CRM's source into its own tree. CRM is never written to. The wrapper reads CRM's tree and `node_modules`, applies an overlay and structural transforms through Vite plugins, and writes its own output and its own `crm.html`.

In our tests the app was called `crm_custom` and its command line `crmc`. It is a reference design from the research; it is not published in this repository.

## Why this and not copy + overlay

| Concern | v1 copy + overlay | Wrapper build |
|---|---|---|
| Source of truth | A frozen copy of CRM `src` | CRM's own tree, at the commit that is checked out |
| Dependencies | A second install and lockfile | One `node_modules`, shared with CRM |
| Edits | Whole-file replacement | New files, structural transforms with an anchor count of 1, whole-file replacement only for pinned leaf files |
| Drift | Nothing compares overlay and upstream | A lock records upstream hashes; the check fails the build on drift |
| Serving | Wins `/crm` by install order, forked boot page | `www/crm.py` delegates to CRM's own, so the permission gate is kept |

## What had to change in the Vite config

The wrapper imports CRM's own `vite.config.js` (loaded with `--configLoader native`) and adjusts it. Four adjustments were needed, each found by an observed failure:

1. **Drop `frappeui-build-config-plugin` by name**, so the wrapper's `outDir` and `base` win and upstream's build cannot write `crm/www/crm.html`.
2. **Set `resolve.preserveSymlinks = true`.** Without it, frappe-ui scope ids and keyframe hashes diverge and cascade into 14 or more chunk hashes. With it, a baseline build was byte-identical to the stock bench build (219 of 219 non-map assets).
3. **Write `crm.html` next to `outDir`, not inside it.** Otherwise the service-worker plugin precaches it.
4. **Keep the PWA plugin's output following `outDir` and `base`** (it does so without extra work).

Sketch of the wrapper config (paths and plugin set shortened):

```js
import path from 'node:path'
import fs from 'node:fs'

const FE = process.env.CRM_FRONTEND   // CRM's frontend directory
const OUT = process.env.CRM_OUT       // wrapper output directory
const upstream = (await import(path.join(FE, 'vite.config.js'))).default

export default async (env) => {
  const cfg = await (typeof upstream === 'function' ? upstream(env) : upstream)
  const flat = cfg.plugins.flat(Infinity).filter(Boolean)
  cfg.plugins = flat.filter((p) => p.name !== 'frappeui-build-config-plugin')   // 1
  cfg.plugins.unshift(...customPlugins())      // overlay resolver + SFC/JS transforms
  cfg.plugins.push(copyIndexHtmlBesideOutDir(OUT))                               // 3
  cfg.root = FE
  cfg.resolve = { ...(cfg.resolve || {}), preserveSymlinks: true }               // 2
  cfg.base = '/assets/crm/frontend/'
  cfg.build = { ...(cfg.build || {}), outDir: OUT, emptyOutDir: true, sourcemap: true }
  return cfg
}
```

## Structural transform example

A transform that inserts one button before the "Convert to Deal" button in `Lead.vue`. It parses the SFC, requires **exactly one** anchor, and throws (so the build fails) otherwise:

```js
import { createRequire } from 'node:module'
const req = createRequire(process.env.CRM_FRONTEND + '/package.json')
const { parse } = req('@vue/compiler-sfc')
const MagicString = req('magic-string')
const walk = (n, f) => { if (!n || typeof n !== 'object') return; if (n.type === 1) f(n); (n.children || []).forEach((c) => walk(c, f)) }

export function applyTransform(code, id) {
  const { descriptor, errors } = parse(code, { filename: id })
  if (errors.length) throw new Error('SFC parse error in ' + id + ': ' + errors[0].message)
  const tpl = descriptor.template.ast, hits = []
  walk(tpl, (el) => {
    if (el.tag !== 'Button') return
    const label = el.props.find((p) => p.type === 7 && p.arg?.content === 'label' && /Convert to Deal/.test(p.exp?.content || ''))
    if (label) hits.push(el)
  })
  if (hits.length !== 1) throw new Error(`anchor count=${hits.length} in ${id} (want 1)`)
  const s = new MagicString(code)
  s.appendLeft(hits[0].loc.start.offset, `<Button label="Send Intro" variant="subtle" @click="() => $emit('send-intro')" />\n`)
  return { code: s.toString(), map: s.generateMap({ hires: true, source: id, includeContent: true }) }
}
```

The transform runs before the Vue plugin on raw SFC text. The sourcemap points at the pristine upstream file, and its `sourcesContent` is the untouched original.

## Measurements

Measured with `/usr/bin/time -v` on a shared, loaded host (load average 6 to 12), so wall times are noisy.

| Build | Wall | Peak RSS |
|---|---|---|
| Baseline, no preserveSymlinks | 29.0 s | 2.23 GB |
| Baseline, preserveSymlinks | 36.7 s | 2.24 GB |
| Final (overlay + transform + preserveSymlinks) | 44.6 s | 2.02 GB |
| Final inside a read-only sandbox | 49.5 s | 2.06 GB |

- 3,534 modules transformed; 418 files (185 sourcemaps).
- The read-only-sandbox run succeeding proves the build cannot write to the bench.
- Reproducible: two builds were byte-identical for all non-map files; 2 of 185 maps differed run to run.
- The marker added by the transform appears exactly once in the output, in the Lead chunk.
- Memory gate used by the wrapper: about 2.5 GB free for a build, and a 4 GB gate in later versions. A full `bench update` on a small host hit the gate every time it was tried.

Later runs served the built bundle on a disposable bench and checked it in a browser: custom markers present, runtime phase `done`, no console errors, and the same bundle hash as earlier runs.

## Operational notes

- A second SPA build is the price: 30 to 50 s and about 2 GB of memory. A pilot host should have about 6 GB available before `bench update`.
- `/crm` is served by the wrapper's `www/crm.html`, which wins by install order. The wrapper's `www/crm.py` delegates to CRM's own so the permission gate is kept. Rollback to stock is explicit (see [06](06-upgrade-ledger-and-heal.md)).
- Two service workers (CRM's and the wrapper's) sit on related scopes. Whether the update flow can serve a stale stock bundle after an upgrade was not verified.
