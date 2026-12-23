# Spek Studio User Guide

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The structural preview validates reviewed source coordinates and renders offline, not selecting assertions heuristically, discovering templates or producing substitute prose. It is not a production editorial layout or a SemantiK realization. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


The desktop atelier is a local preview and template-management application, launched with `START_SPEK.bat`, `OUVRIR_SPEK.cmd` or `Spek_Template_Manager.pyw` from the Spek repository. The typed-article path and the optional recursive composition preview are different operations. Neither selects canonical facts, approves a mapping or publishes to GitHub. For current production work, inspect the registry before opening or building an article.

## Choose the task you actually want

| I want to… | What I click | What I get |
| --- | --- | --- |
| See how a Kristal is intended to be represented | **Open a Kristal…** | Read-only identity, declared metadata, and any explicit AI-authored proposal/review found in the local registry |
| Compare the 127 editorial proposals | **Template library → wiki → Kristals · proposed compositions (127)** | Read-only rationale, ordered sections, source status and missing template types |
| Study a reusable composition | **Template library → wiki → AI compositions (19)** | Its ordered layouts and required typed slots |
| Preview an article that already has realized expressions | **Open an article…** then choose `article.json` and `realizations.json` | Enables **Verify** and **Preview in HTML** |
| Manage a template | Select a category, profile or layout on the left | Its preview and a contextual management area; JSON editing under **Advanced** |
| Understand current behavior | **Step-by-step guide** tab | Guidance without switching to another app |

## Path A — Open a Kristal

1. Click **Open a Kristal…** and select a real Kristal folder, for example under `C:\mycode\Kristal\locals`.
2. Read the displayed identity, native-model declaration, and any AI-authored registry proposal. The five inspected Kristals also have source-based review detail from the supplied snapshot.
3. Explore the proposal's **ordered sections**, rationale and missing specialized templates. Where the source pin is available, the app may compare the observed snapshot file's **raw SHA-256** with the local file; this is **not** an authenticated canonical state commitment.
4. **Do not expect the finished Wiki page at this step.** Opening a Kristal does not auto-select assertions, call SemantiK or generate prose. Only an explicitly prepared article and realizations can be compiled.

If the application says **no approved assignment**, that is accurate. `kristal-ai-proposals.json` contains candidates; `kristal-assignments.json` is the distinct, currently empty approved-assignment registry.

## Path B — Preview an article

1. Click **Open an article…** and choose the reviewed editorial `article.json`.
2. Select its corresponding `realizations.json` supplied from a genuine upstream process (demo fixtures are also available for learning).
3. Choose an available language (**FR**, **EN** or **IT**) and click **Verify**. This checks the local Spek contracts, **not** release authorization.
4. Click **Preview in HTML**. Spek compiles a **private temporary site** and opens the page in your browser. **Nothing is published.**

You can test the compiler from a terminal:

```powershell
cd C:\mycode\Spek_Semantic-publishing\Spek
py -3 -m spek check --source examples/article.json --realizations examples/realizations.json --layouts layouts
py -3 -m spek build --source examples/article.json --realizations examples/realizations.json --layouts layouts --languages fr --formats html --out dist-preview
```

## Path C — Manage templates

- The historical editorial families live under `template_library/`: `wiki/`, `educational/`, `scientific/`, `report/`, `book/`. The separate `rhetorical/templates/` catalog contains 62 recursive definitions. The presence of a category does not qualify every layout or end-to-end workflow.
- The **eight executable layout contracts** remain in `layouts/` at the Spek repository root.
- The manager provides browsing, editing and validation safeguards, including backups and checks against incompatible changes. The **Advanced · JSON Editor** is for intentional manual changes, not for editing canonical Kristal data.
- The 19 AI compositions and 127 AI proposals describe editorial intentions; Spek **does not infer a new composition** when you browse a Kristal.

## Path D — Recursive private preview and production inspection

Use the optional recursive preview in the SemantiK options of the Wiki preview tab when an explicit composition instance and realization bundle already exist. The typed `article.json` route is not interchangeable with a recursive `spek.composition-instance/1.0`.

For current registry-first development, use the actual checkout root and inspect the commands before running them:

```powershell
py -3 scripts/orchestrer_registre_spek.py --help
py -3 scripts/piloter_agriculture_registres.py --help
py -3 -m spek compose-check --instance PATH_TO_INSTANCE.json
```

The owner's registry guide names `inspect`, `scaffold`, `check` and `build`; use its exact inputs rather than inventing a new plan. The recursive checks establish local structure. A SemantiK result must match the explicitly supplied request and source IDs; even a successful local preview is neither publication nor a canonical update. See [Local build and verification](Local-Build-and-Verification).

## Why buttons may be disabled

**Verify** and **Preview in HTML** need **both** an `article.json` and a `realizations.json`. A raw Kristal directory is not enough. Missing source/realizations, incomplete slot cardinalities and unsupported language are real blockers, not UI bugs.

If the `.pyw` starts without a visible window, launch `DIAGNOSTIC_TEMPLATES.cmd`. Errors may be logged under `%LOCALAPPDATA%\Spek\TemplateManager\launcher-errors.log`.

Next: [[127 Kristal Composition Registry]], [[Wiki Draft Workflow]], [[Troubleshooting]].
