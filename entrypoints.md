---
title: Entrypoints
---

# Entrypoints

This is the canonical source map for the Carpentries/Sandpaper workshop. Edit source Markdown and R Markdown; never hand-edit generated `site/` pages or theme assets.

## Learner and facilitator surfaces

| Source | Responsibility |
| --- | --- |
| `config.yaml` | Navigation: twelve chapters across two days, setup, glossary, field reference, reference, extended practice, and the Day 2 guide. |
| `index.md`, `README.md` | Three workshop outcomes, two six-hour sequences, standalone 55-minute overview, and start links. |
| `episodes/session-1.Rmd` | Real Yukon–Fraser rows introduce the progressive workflow comparison; a shared Abundance example, inline term explanations, Central Coast scale question and NuSEDS handoff follow; 40 teaching + 15 activity minutes. |
| `episodes/session-2.Rmd` | Three-column guided sketch of one key variable, minimal drawing conventions with a generic skeleton, and the simplified metamodel example as a collapsed answer key, 55 minutes. |
| `episodes/session-3.Rmd` | Human dictionary, decomposition, and peer review, 65 minutes. |
| `episodes/session-4.Rmd` | Build the SDP, 40 minutes. |
| `episodes/session-5.Rmd` | Mapping and required human–AI comparison, 70 minutes. |
| `episodes/session-6.Rmd` | Codes and term gaps, 30 minutes. |
| `episodes/session-7.Rmd` | Validation, EML, and test publication, 45 minutes. |
| `episodes/session-8.Rmd` | Reuse, local/shared scope and representation decisions, 60 minutes. |
| `episodes/session-9.Rmd` | SKOS vocabulary construction and stewardship, 75 minutes. |
| `episodes/session-10.Rmd` | RDF/OWL model and limited reasoning/conformance checks, 90 minutes. |
| `episodes/session-11.Rmd` | Bridge construction, term types, mapping consequences and evidence, 75 minutes. |
| `episodes/session-12.Rmd` | Term-request preview, contribution or clarification draft, and review lifecycle, 60 minutes. |
| `learners/setup.md` | Download, project layout, package pins, and optional live AI setup. |
| `learners/glossary.md` | Plain-language concepts and stable first-use anchors. |
| `learners/field-reference.md` | Workshop field guide linked to the canonical SDP specification. |
| `learners/reference.md` | Paths, checkpoints, software boundaries, and `#teaching-record` status. |
| `learners/extended-practice.md` | Five optional same-source labs outside the 720-minute route; the Chapter 2–3 human checkpoint remains required. |
| `learners/advanced.md` | Day 2 prerequisites and artifact guide; retained URL replaces the former short extension. |
| `instructors/instructor-notes.md` | Delivery formats, two six-hour schedules, overview route, facilitation, publication-preview fallback and preparation checks. |
| `profiles/learner-profiles.md` | Design needs and success criteria for each audience. |
| `links.md` | Shared external references and workshop-kit download link. |

The hands-on source is `nuseds-fraser-coho-2023-2024.csv`, 173 rows and 14 columns. Chapter 1 separately compares pinned Yukon/Fraser excerpts in `episodes/files/intro-comparison/`; they do not replace or enter the kit checkpoints. Project root `fraser-coho-workshop/`, dataset ID `fraser-coho-workshop`, table ID `escapement`, and package output `output/fraser-coho-workshop-sdp` are fixed across the twelve chapters. Day 2 adds context artifacts in `semantic-lab/`, not canonical SDP columns or changed source records.

## Kit and evidence

- `episodes/files/fraser-coho-workshop/`: canonical kit inputs, worksheets, scripts, recorded AI outputs, and `draft-sdp`, `seeded-sdp`, and `reference-sdp` checkpoints.
- `episodes/files/fraser-coho-workshop.zip`: downloadable archive of that kit, served as `files/fraser-coho-workshop.zip`.
- `learners/reference.md#teaching-record`: the learner-facing status of the public KNB Test Node rehearsal. Replace pending wording only after verifying the actual record and receipt.
- `episodes/files/fraser-coho-workshop/semantic-lab/`: Day 2 vocabulary, model, bridge, contribution examples, blank worksheets, source pins and scoped checking scripts. Classroom IRIs use an `example.org` namespace and do not constitute official shared terms or organization-owned releases.
- `episodes/files/intro-comparison/`: source-column-preserving Yukon and Fraser excerpts, selected record criteria, source pins and checksum manifest. The prepared comparison in Chapter 1 remains a teaching draft, not a scientific mapping approval.
- `episodes/files/workflow-explorer/`: Chapter 1's interactive comparison. `workflow-explorer.js` owns the four-phase content, cumulative reveal and in-place detail, including Phase 2's two-record shared-meaning example; `workflow-explorer.css` uses Varnish/Bootstrap tokens; `index.html` is the standalone projection/annotation view. The chapter owns the accessible text equivalent and visible comparison table. No Codex host APIs, accounts, inference calls or external runtime libraries are required.
- `episodes/fig/comparison-workflows.svg`: optional static interpretation-loop overview, generated with editable Mermaid by `scripts/prepare-intro-comparison.py` and linked from Chapter 1's text equivalent.
- `episodes/fig/record-to-reuse.svg`: supplementary worked preview, generated by `scripts/prepare-workshop-assets.py` using values from the first source row. That script owns the SVG layout and also exports an editable `record-to-reuse.mmd` graph; Chapter 1 describes the route in prose.
- `episodes/fig/outcomes-overview.svg`: supplementary picture of how the three intended outcomes connect, from the same script with an editable `outcomes-overview.mmd`. Chapter 1 explains the outcomes in its two-day preview.
- `episodes/fig/drawing-convention.svg`: Chapter 2's generic drawing skeleton, from the same script with an editable `drawing-convention.mmd`. It holds no dataset values or worked interpretation, so it can sit before the activity. Keep worked content out of it; the worked sketch in the next item stays in the answer key.
- `episodes/files/fraser-coho-workshop/reference/measurement-sketch-*`: Chapter 2's focused drawing, editable Mermaid source, and node/edge evidence tables, exported by the same script. The chapter shows them, and links the expanded dataset graph, only inside the collapsed answer key after the activity. The sidebar provides chapter navigation; figures explain the data rather than repeat the contents.

Bruno and Tom have reviewed the reference's scientific answer key and requested no changes; record any later review in `reference/scientific-review-packet.md`. Do not turn a passing check or test upload into an approval claim. Keep recorded AI output distinguishable from human-authored teaching material; the required comparison must remain available without accounts, keys, or purchased credits.

The SDO conventions, module/bridge guide, metamodel view and term-request template informed Day 2. Coordination and proposed upstream documentation improvements live in the existing [MetaSalmon hub card](https://github.com/salmon-data-mobilization/metasalmon/blob/main/knowledge/workshop-curriculum-and-sdo-guidance-2026-09-08.md); suggestions are drafts, not changes to SDO governance or definitions. Source pins belong with each lab artifact. No new package APIs, ontology definitions or SDP schemas are introduced by the curriculum.

## Maintainer scripts

| Script | Responsibility |
| --- | --- |
| `scripts/prepare-intro-comparison.py` | Check pinned intro excerpts and render the comparison SVG/Mermaid offline; `--refresh-sources` explicitly retrieves pinned source records. |
| `scripts/build-reference.R` | Build the technical reference package from the declared workshop inputs. |
| `scripts/seed-reference.R` | Generate and retain semantic candidate evidence for the reference workflow. |
| `scripts/complete-reference.R` | Apply the documented technical reference metadata and export preparation. |
| `scripts/check-workshop.py` | Check consistency across the source lesson, kit, paths, and identifiers. |
| `scripts/check-semantic-lab.py` | Orchestrate supplied reference vocabulary/model/bridge checks. No learner review is performed or claimed. |
| `scripts/build-workshop-kit.py` | Generate HTML reading companions (including nested Day 2 pages), inventory all distributed bytes and assemble the downloadable kit. |
| `scripts/prepare-site.R` | Extend the installed Varnish head with shared navigation styling and the workflow explorer's stylesheet/deferred script before builds. |
| `scripts/prepare-review-preview.py` | Build a committed revision in a disposable clone, check the rendered site, and package it for a shared Netlify review preview. |
| `scripts/verify-test-record.py` | Verify the test catalog record through anonymous, read-only requests; it does not upload or change access. |

Read each script's inputs and options before running it. Keep its technical results separate from pending domain review and the actual test publication receipt.

## Software and source authority

R setup and the lesson lockfile pin metasalmon **v0.5.0**; Python setup pins metasalmonpy **v0.4.0**. The R-native review queue and metadata setters are not available in this Python release. The Python lane uses the stated alternatives and supplied candidate evidence. Verify the full path against a newly released version before retiring a workaround, and change setup and build pins together.

The Chapter 7 reference checkpoint supplies checksum-bound semantic evidence and accepted-selection files because the pinned R release checks these files without a complete public producer API. Recheck and retire this prepared-checkpoint workaround when a documented release supplies and verifies the whole producer workflow.

The [SDP specification](https://github.com/salmon-data-mobilization/smn-data-pkg/blob/main/SPECIFICATION.md) owns format validity; its [field reference](https://github.com/salmon-data-mobilization/smn-data-pkg/blob/main/docs/field-reference.md) owns the full field inventory. Workshop guides explain these sources rather than creating a parallel schema or validator.

## Presentation conventions

Use Sandpaper's native `group-tab` control for software alternatives. Inside it, only `### R`, `### Python`, and `### Spreadsheet` are tab headings, in that order. For a subsection within a lane, use a span such as `[Subsection]{.h4 .d-block role="heading" aria-level="4"}`; another Markdown heading creates another tab.

Varnish/Bootstrap owns colors, spacing, typography, and tab behavior. `styles/workshop-navigation.css` supplies the Day 1/Day 2 sidebar divider using Bootstrap's border tokens and spacing scale. `scripts/prepare-site.R` includes it in the installed Varnish head through pkgdown's local template override at `site/pkgdown/templates/head.html`; that file is generated and ignored. Keep navigation styling in the shared source, without style attributes, page-local CSS or custom tab JavaScript. The two selectors cover both ordinary chapter links and Chapter 8's current-page button. Retire this customization when Sandpaper supports native sidebar groups. Inspect rendered pages when changing navigation, headings, tables, diagrams, or download links.

The same head adapter loads the workflow explorer assets through the template's site-root prefix so nested instructor pages resolve them correctly. The script only runs where `#salmon-workflow-guided` exists, including the all-in-one lesson. Keep the diagram's assets in `episodes/files/workflow-explorer/`; do not copy the conversation prototype or its host wrapper into generated pages. Verify cumulative Next/Previous, full view, in-place expansion, Play/Pause, reduced motion, narrow layout and the text fallback after changing its behavior.

Write the chapters for learners: explain the problem, show the evidence and give the next activity. Keep delivery instructions in the instructor guide, maintenance instructions here, and the reference package's review and publication status on the reference page. Preserve scientific uncertainties where they affect interpretation.

Known theme limitation: with Sandpaper 0.20.2 and Varnish 1.1.1, the fixed “Search the All In One page” button overlaps the lesson title at a 560-pixel viewport, even with the shortened workshop title. The installed theme exposes no lesson-level search-label option. Keep the canonical theme and recheck this limitation after a Varnish upgrade; retire this note when the header fits at narrow widths.

## Checks

From the repository root, run the workshop consistency check and the Sandpaper checks:

```bash
python3 scripts/prepare-intro-comparison.py
python3 scripts/check-workshop.py
python3 scripts/check-semantic-lab.py  # requires semantic-lab/scripts/requirements.txt
Rscript --vanilla -e 'sandpaper::check_lesson()'
Rscript --vanilla -e 'source("scripts/prepare-site.R"); sandpaper::build_lesson(rebuild = TRUE, preview = FALSE)'
git diff --check
```

The rendered site is `site/docs/`. `check_lesson()` checks lesson structure; inspect the built pages and local links as well. Sandpaper places setup inside `index.html#setup`, renders glossary and reference pages at the site root, and rewrites links to Markdown files as HTML links. Downloadable Markdown references therefore need matching HTML companions or another explicitly supported download route.

The Day 2 reference checks use pinned rdflib 7.1.4, owlrl 7.1.4 and pyshacl 0.30.1 in a separate environment. The learner commands require the actual preparation checkpoint; `check-semantic-lab.py` is explicitly maintainer inspection of shipped drafts. Preserve that distinction in the validation receipt. The script calls the existing teaching checks and does not replace SDO's own parser, profile, consistency or governance checks.

The consistency script checks the lesson/kit contract; it does not replace running the literal R/Python build, validating the generated package and EML, or verifying the actual test catalog record. Technical checks do not supply domain review.

## Site deployment

`.github/workflows/sandpaper-main.yaml` builds and deploys on a push to `main` or `master`, or a manual workflow run. It provisions R 4.4.2, Pandoc, and the lesson dependencies, then runs `sandpaper:::ci_deploy(reset = reset)`. A successful local build is evidence about the local toolchain; inspect the workflow outcome before claiming the published site is current.

After changing navigation styling, run the deployment workflow with `reset = true` to refresh Sandpaper's cached aggregate pages as well. The local preparation script invalidates the two instructor-notes HTML files; CI checks out its cached site later, so it needs the workflow reset. Retire this extra reset when Sandpaper tracks local template changes for every page.

## Shared review previews

For every new or updated PR (also called an MR), publish a shared preview before
inviting collaborators to review. This is a required maintainer publishing step;
The automatic workflows in this PR require the one-time setup in
[Automated shared review previews](automated-review-previews.md), followed by a
successful live trial before they can be considered enabled. Once enabled, each
successful current PR build publishes a Netlify draft and adds a
**Workshop preview / Netlify** link to the PR checks. GitHub Pages remains the
merged lesson; Netlify hosts review copies. Verify the preview receipt and
inspect affected pages before inviting review.

### Optional local preparation for reviewed code

The following local route executes Python and R from the selected revision with
the builder's own permissions. A temporary clone is not a sandbox. Use this
route only for code you have reviewed and trust; prefer the isolated GitHub
build for automatic previews.

1. Commit the intended source changes. Run the helper from the repository root:

   ```bash
   python3 scripts/prepare-review-preview.py --ref HEAD
   ```

   It needs Python 3, Git, R, Pandoc and the Sandpaper/Varnish lesson tools. It
   builds only the named commit in a disposable normal clone, so it also works
   when invoked from a Git worktree. The output directory contains the build
   log, checked site, deployment ZIP and checksum manifest. Untracked files are
   excluded. Inspect any Sandpaper notes in the log.

   The default uses the lesson's renv profile. If that profile cannot be restored,
   `--installed-packages` uses the installed R libraries and records that choice
   and tool versions in the receipt; disclose this in the PR's validation notes.
   A rendered preview does not prove the classroom code ran successfully.

2. Upload the generated ZIP to a dedicated preview project in Netlify. Use
   **Add new project / Deploy manually** for the first upload and name it
   `salmon-workshop-pr<N>` once the PR number is known. For updates, use **choose
   a file** in that same project's overview. Do not upload to another PR's
   project. The ZIP supplies `netlify.toml` because Netlify otherwise mistakes
   Sandpaper's rendered `config.yaml` for a Hugo source project. Only `public/`
   is served; the source clone, build log and local manifest stay local.

3. Wait for a successful deploy. Open its public URL without Netlify credentials,
   check the affected pages and diagrams, and test the workshop ZIP download.
   Confirm `<preview-url>/_preview.json` reports the intended full commit hash.
   Keep the deployment permalink from Netlify's deploy details as a fixed link
   to the reviewed snapshot; the project URL shows its latest upload. Netlify's
   retention policy can remove older, superseded deploys.

4. Add or refresh **Review preview** near the top of the PR description, using
   the template below. If a newer commit has not yet been deployed, mark the
   preview stale. Do not present an older snapshot as the current PR. Keep a
   failed build pending, with its blocker, until it can be published and checked.

   ```markdown
   ## Review preview

   - Shared preview: [Open the workshop](https://salmon-workshop-pr<N>.netlify.app/)
   - Snapshot: [Open this deployment](<deployment-permalink>)
   - Previewed commit: `<full-commit-hash>`
   - Pages to review: <direct links to changed chapters or instructor pages>
   ```

PR #7's initial preview is at <https://salmon-workshop-pr7.netlify.app/> for commit
`e2671169ea355518942219f10b2413337bdcf223`. That initial manual bundle predates
`_preview.json`; its commit was verified during publication. New bundles include
the machine-readable receipt.

For agent-assisted publishing, prepare the preview and the exact PR text before
requesting permission for GitHub writes. Show the complete proposed text and
obtain Brett's approval before pushing or creating/updating a PR. Brett can then
tag collaborators himself; review requests, replies and mentions by an agent
need separate explicit approval. This workflow does not grant posting or
credential-management permissions.

