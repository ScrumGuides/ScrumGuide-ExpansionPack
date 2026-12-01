# OpenGuidePlatform adoption

## Current installation: stable OGP v2.2.3

The coordinated updater selects published stable OGP `v2.2.3`, source `a2eea8ffbc7a8d7d1f2ca9f2c6677838b801d9a2`, with platform ring `production`. Its full Linux release pipeline passed before adoption. Site delivery environments remain independent of the platform ring. Preview OGP requires explicit, exact, expiring operator approval for temporary testing; production rejects previews. See the task PR for consumer build and hosted verification evidence.

## Historical attribution adoption: OGP v2.2.0-Preview.1

The coordinated Update workflow selects `v2.2.0-Preview.1`, OGP source `e3a623c0926095eb14968075b43f364103c61cc6`, with platform ring `preview`. The installation, native Hugo dependency and existing shared workflow callers select that version. Site delivery configuration and deployment permission are unchanged.

All 30 attribution files moved to their declared guide content roots: `data/contributors.yml` (or the existing `.yaml` extension) and `data/translators.<language>.yml`. No attribution records, roles, edition associations or localized names were edited. Preservation evidence compares 42 resolved credit selections and all 31 PDFs with the installed v2.1.0 baseline. Guide bodies, creator profiles and bespoke layouts remain intact.

Validate through `./build.ps1 -Target preview` and `./build.ps1 -Target production`. Evidence for this adoption is retained under `.processing/attribution-preview` and `.processing/attribution-production`. These checks do not approve production promotion. Preserve Klingon exclusions, excluded-guide cascades, partial translations and fallback intent. Existing missing-translator findings require owner-confirmed identities; this adoption does not fill them automatically. Independent managed-agent controls remain the recorded adoption blocker.

## Historical adoption evidence

The remaining sections describe prior releases and decisions; the current installation above supersedes their version and file-location descriptions.

## OGP v1.1.8

The coordinated updater selected [OGP v1.1.8](https://github.com/nkdAgility/OpenGuidePlatform/releases/tag/v1.1.8). The installation, native Hugo module, shared workflow and contributor links use that release.

The metadata migration moves 19 existing translation-team credits into language-specific contribution files. It retains existing website roles and stores the [ordered legacy author lists](adoption-history/legacy-author-lists.md) for cases where the old PDF metadata and website credits disagree. Persian names and fonts retain their original spellings. Guide bodies and all 31 supplied PDFs match the pre-migration hashes. Hugo 0.169.0 publishes the historical Polish PDF directly at its existing URL. It also serves the Dutch PDF directly in canary and preview, where Dutch is enabled.

Run `./build.ps1 -Target preview`, `./build.ps1 -Target production` and `./build.ps1 -Target canary -PullRequestNumber <number>` to reproduce local validation. Prepare may warn when an existing translation has no translator credit on record. Confirm those credits with the guide owner before adding names. The Gallery module remains unavailable, so coordinate agent setup or a review-sheet handoff with the team.

## Earlier v1 adoption — 15 September 2026

The supported updater installed `v1.0.1` (OGP source `1013e1c2faad7bc314c5274177280fa8c6ed6cd3`). Settings select floating stable `v1`, and the shared build caller uses `@v1`. PR, main, version-tag, merge-group and manual triggers remain present. Deployment remains disabled.

### Site validation fixes

- Added 30 missing language root/history/translation wrapper pages and 29 latest-edition aliases. Existing translation bodies and fallback behavior are preserved.
- Assigned the global download/translation aliases to the core guide only; retained the Italian historical URL on the historical edition.
- Supplied missing UI labels, with explicit English fallbacks for untranslated history controls.
- Repaired Planguage image paths using its existing assets and removed two dangling hyperlink wrappers while retaining their text.

All 31 supplied PDF hashes match the preserved baseline. Independent review verified that existing guide bodies change only in the Planguage URL repairs. The existing exclusion cascades also set `publishResources: false`, including the Italian wrapper, so excluded guides do not leak bundled PDFs or images.

The released `v1.0.1` passes root-entry-point Prepare, Build and Validate for canary, preview and production, with no ERROR lines. Run `./build.ps1 -Target <target> -PullRequestNumber 345` for each target. Reports are `.processing/released-v1-canary.log`, `.processing/released-v1-preview.log`, and `.processing/released-v1-production.log`. Candidate platform and consumer diffs received independent read-only reviews. `gh actions-lock --verify` passed for the supported action locks; the reusable OGP caller is not covered by that lockfile.

OGP PR #48 fixed source discovery of environment exclusions and empty GitHub comment responses; its required hosted checks passed and stable release verification succeeded. Final hosted checks on this consumer PR remain required before merge. Local artifact verification is separate from deployment or visual-equivalence evidence.

No production deployment, rule bypass or release tag is part of these source fixes.
## Earlier adoption evidence and unresolved checklist

The following records the earlier preview adoption work; it is historical evidence, not a claim that v1 acceptance has passed.
## Status — 15 September 2026

Installation succeeded on `codex/ogp-adoption` using `v0.5.6-Preview.1`, source
`6e85901bebeca53a002be88b2d011b9060706cd7`. The native Hugo dependency,
installation record, launcher, managed skills and instruction shims were updated together.
No guide content or supplied PDF has been edited. No site has been deployed.

The site-owned main caller preserves PR, main, merge-group and manual validation,
concurrency and the hosting-secret mapping. Deployment remains disabled. Existing
cleanup is retained while its environment naming is reconciled with OGP.
Historical agent instructions, the embedded main workflow and the manually disabled
duplicate-key Azure workflow are byte-preserved under `docs/adoption-history/`.
Site-specific rules are in `site/AGENTS.md`, `.github/AGENTS.md` and the scoped
Copilot instruction file. Root shims are platform-managed symbolic links.

## Acceptance baseline

Follow platform E11 and the first-adoption contract. Keep the site's 15 guides,
edition structure, partial translations, supplied PDFs, custom homepage,
core/extension catalogues, categories, creators and markup overrides.

- Preserve canary, preview and production as distinct targets. Canary currently
  permits expired content. Adaptive Enterprise and Emergent Strategy and Depoyment
  are excluded from preview and production; Planguage is excluded from production.
  Preserve the existing spelling in public paths.
- Preserve production language enablement, including Klingon's exclusion. This
  does not authorise a new permanent all-target prohibition.
- Update native module identity, checksums, platform tooling and workflow version
  together. Do not leave a module-only adoption or edit installation hashes by hand.
- Preserve unrelated wiki, discussion, stale-issue and PDF language test workflows.
  Reconcile the main workflow, PR cleanup and agent guidance deliberately.
- Verify routes, catalogue exclusions, downloads, source/PDF hashes, language
  fallbacks and appearance. Production deployment requires separate approval.

## Existing-site diagnostic baseline

Hugo Extended 0.164.0 built the unchanged source with its existing
`github.com/nkdAgility/HugoGuides/module v0.8.3` dependency.

| Target | Exit | ERROR lines | Output files | HTML files | PDF files |
| --- | --- | --- | --- | --- | --- |
| canary | 0 | 0 | 499 | 210 | 31 |
| preview | 0 | 0 | 483 | 202 | 31 |
| production | 0 | 0 | 329 | 132 | 22 |

These are direct Hugo diagnostic builds, not OGP acceptance builds or browser
verification. Existing warnings include deprecated language configuration,
contributor-template `IsSet` type warnings, debug logging and missing translation
keys. They require comparison/disposition during adoption; a successful build
does not establish their correctness.

Local evidence is under `.processing/ogp-adoption/baseline/`: source hashes,
per-target build logs and output path/hash inventories. All captured Markdown
and PDF source hashes were unchanged after the builds. Evidence is ignored by
Git and must be retained or reproduced for the eventual adoption review.

Reproduce from the baseline revision using PowerShell. A short cache path avoids
the Windows Git `$GIT_DIR too big` failure encountered with a deep cache path:

```powershell
$baseline = Join-Path $PWD '.processing/ogp-adoption/baseline'
$env:HUGO_RESOURCEDIR = "$baseline/resources"
$baselineCache = Join-Path $env:TEMP 'ogp-scrum-cache'
foreach ($target in @('canary', 'preview', 'production')) {
    hugo --source site --config "hugo.yaml,hugo.$target.yaml" `
        --environment $target --destination "$baseline/$target/public" `
        --cacheDir $baselineCache
    if ($LASTEXITCODE -ne 0) { throw "$target baseline failed" }
}
```


## Historical acceptance blockers

1. **Existing Polish alias rejected by OGP schema.** Prepare discovers
   `pl/pl/downloads/index.html` and `pl/pl/download/index.html` from the existing
   Polish translations aliases. The baseline actually contains these paths.
   The released `site-policy.schema.json` permits only one optional path segment
   before `download(s)`, so it rejects its own discovered inventory at
   `/wrapper/legacyAliases/12/targets/0`. Preserve the source aliases and public
   paths; OGP must support this existing Hugo output in discovery validation.
2. **Shared cleanup does not preserve the site environment name.** The existing
   site cleanup targets `canary-<PR>`. Released OGP `guide-site-close-pr.yaml`
   hardcodes `<PR>` and exposes no environment input. Add a supported environment
   input or shared delivery-context resolution before migrating cleanup and
   enabling preview deployment. Delivery configuration retains `canary-{pr}`;
   the canary URL must be confirmed against the actual Azure deployment before
   acceptance.

Installed Prepare reports are under `.processing/ogp-adoption/installed-*/prepare/`.
Diagnostic rendering against the new native module is under
`.processing/ogp-adoption/native-diagnostics/`; these direct Hugo builds do not
replace the blocked root-entry-point acceptance builds. No generated discovery
file, schema or installation checksum was edited to bypass a check.

## Native-module diagnostic comparison

All three diagnostic builds completed with exit code 0 and no ERROR lines.
Their complete output-path sets match the preserved baseline: canary has 499
files (210 HTML, 31 PDF), preview 483 (202 HTML, 31 PDF), and production 329
(132 HTML, 22 PDF). Every output PDF hash matches. All 171 captured Markdown
and PDF source hashes remain unchanged.

Some HTML, JSON and XML hashes differ. The preview homepage difference is the
expected module identity/version in its debug table; the remaining differences
still require disposition, followed by browser checks. Path and PDF equivalence
alone does not establish rendered-content or visual equivalence.

The workflow lockfile was generated with `gh actions-lock --no-narrow` and
`gh actions-lock --verify-local` passed for all seven active workflows. This
covers tool-supported action dependencies; it does not lock the reusable OGP
workflow reference. The main caller retains automatic GitVersion-based target
selection, with an explicit manual override, and `deploy: false`.
## Historical remaining work

- [x] Preserve current-main baseline and create the agreed adoption branch.
- [x] Install the released coordinated platform and migrate the main caller.
- [x] Preserve bespoke site rules and archive inactive legacy files.
- [ ] Resolve OGP alias-schema support and configurable cleanup environment.
- [ ] Pass root-entry-point Prepare, Build and Validate for all three targets.
- [ ] Verify route/catalogue/download equivalence and browser appearance.
- [ ] Reconcile contributor getting-started commands with the root entry point.
- [ ] Resolve the independent agent-control enforcement requirement in managed adoption guidance.
- [ ] Complete independent review of acceptance evidence and commit the verified migration.
- [ ] Verify the adoption preview separately from production approval.
