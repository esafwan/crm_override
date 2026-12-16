# 07. A maintained fork

A branded, supported fork of Frappe CRM is feasible. This page records the licence position, the drop-in mechanics we exercised, and a sync plan. It is research, **not legal advice**; get counsel before launch.

## Licence position

CRM is licensed under the GNU AGPLv3 (the repository's `LICENSE`; one metadata file says GPL-3.0, which a fork should fix to AGPL-3.0-only).

- A modified CRM is a modified work. Conveyed or served over a network, it stays AGPLv3 (sections 5, 10 and 13 of the licence).
- Section 13: every deployment of the modified fork, including a hosted one, must offer its users the Corresponding Source. Practical mechanism: a source link in the UI plus a public tag per release.
- Selling or charging for it is allowed; restricting the licence is not (section 7).
- Files you add inside the fork ship under AGPL in that combination. Separate add-on apps might be separate works, but that is a grey area with little case law, so word it carefully.
- Trademark: use your own product name and logo; remove the Frappe CRM logo; no domains or handles containing "frappe". "Built on Frappe CRM" is descriptive use. Whether keeping the internal app name `crm` is acceptable was not confirmed; ask the trademark owner.

### Wording we can use

- "Open source under AGPLv3. You get the full source of every version you run, linked in the app and tagged per release."
- "A branded, supported open-source distribution of Frappe CRM."
- "Installs in place of Frappe CRM on an existing bench without migrating or renaming your data." (observed with names kept)
- "Rollback to upstream keeps your CRM data; we provide an uninstall script for the fork's additions."
- "We track upstream Frappe CRM `version-16` and ship upstream fixes after our smoke tests pass." (no fixed timing until more CI data exists)
- "Where upstream adds an equivalent feature, we retire ours and migrate data." (a policy, not a timing guarantee)

### Wording to avoid

Any description of the fork as closed source, with all rights reserved, or as a private fork (AGPLv3 does not allow that), "no source disclosure needed", "official", "endorsed" or "certified" by Frappe, "Frappe CRM Pro", "compatible forever", and any promise of zero-downtime rollback.

## Drop-in install and rollback (observed on a disposable bench)

Install: back up; record the current commit and remote; point the `crm` app's remote at the fork (the fork branch keeps upstream's name so `bench update` works); fast-forward pull; `bench build --app crm` (about 47 to 58 s); `bench migrate`; clear cache; restart; users reload twice (whether the first reload is stale was not verified). The app directory is shared by every site on a bench, so migrate every site.

Rollback: while the fork code is still installed, run the fork's uninstall script (migrate leaves Custom Fields, database columns, a Module Def, fork tables and Patch Log rows, and deleting a Custom Field does not drop its column). Then restore the upstream remote, reset to the recorded commit, build, migrate, clear cache. Frappe does not refuse a version downgrade.

Authoring rules, each from an observed failure: every fixture record has an explicit `name`; append hook additions at the end of `hooks.py` as mutations (editing existing dict literals silently does nothing); fork patches are appended lines with no trailing comments; namespace modules, doctypes and fields; keep the version file identical to upstream and carry the fork identity in a git tag (editing it conflicts on every upstream release).

## Sync plan

- Branch `ext/version-16`; **merge** upstream `version-16`, never rebase. Do not track `develop`.
- Carry only a small registry file and four single-line touch points (main entry, boot data, sidebar, settings). Cap: 40 carried lines in 8 files. Everything else goes in separate add-on apps registering through a `window.crmExt` registry, or Form Script and Python hooks.
- Nightly CI: merge check, a deterministic healer, build, a runtime smoke test (sidebar entry clickable, settings tab opens, deep-link route loads, boot key present), then a pull request with auto-merge off for the first month. The smoke test is mandatory: a clean text merge missed one semantic drift.
- Conflict budget per rolling 8 weeks: green at 25% or below; amber 25 to 50% (re-point within 5 days); red above 50% (move the feature to an add-on, upstream it, or drop it).
- Measured: about 11.5% weekly conflict rate (3 of 26 independent samples); weekly 2 of 13, monthly 2 of 3. These are small samples and were not re-run.

## Evidence and gaps

Run on a disposable bench: swap-in, a refused double swap-in, rollback with the uninstall script, a refused double rollback, swap-in again, data checksums identical throughout, a killed build recovered with `--resume`, and a smoke runner that told the fork (4 of 4), a broken touch point (3 of 4) and stock CRM (0 of 4) apart. The fork kit's local suite passed 85 of 85.

Not done: the uninstall script on a real add-on with database objects (it ran only on synthetic rows); a swap-in from a networked fork URL; CI on a hosted runner (CI ran on a local runner; the workflow YAML is drafted and not executed on a hosted service); a full build of the patched tree on a roomy host; `get-app --overwrite`; the legal review. Risks: derivative-versus-separate status of add-ons is undecided; semantic drift beyond text; a precedent of a similar fork being archived citing sync burden. Verdict: GO for a staged swap and rollback on a disposable or staging bench; NO-GO for a production site until the gaps above are closed.
