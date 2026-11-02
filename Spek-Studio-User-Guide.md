# Spek Studio User Guide

The desktop atelier is a **local preview and template-management application**, launched with `START_SPEK.bat`, `OUVRIR_SPEK.cmd` or `Spek_Template_Manager.pyw` from the Spek repository. It does not connect to GitHub, make semantic selections or invoke SemantiK Architect on its own.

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
cd C:\mycode\Kristal\Spek
py -3 -m spek check --source examples/article.json --realizations examples/realizations.json --layouts layouts
py -3 -m spek build --source examples/article.json --realizations examples/realizations.json --layouts layouts --languages fr --formats html --out dist-preview
```

## Path C — Manage templates

- The five families live under `template_library/`: `wiki/`, `educational/`, `scientific/`, `report/`, `book/`. Only the Wiki family is currently declared implemented; the other four are reserved.
- The **eight executable layout contracts** remain in `layouts/` at the Spek repository root.
- The manager provides browsing, editing and validation safeguards, including backups and checks against incompatible changes. The **Advanced · JSON Editor** is for intentional manual changes, not for editing canonical Kristal data.
- The 19 AI compositions and 127 AI proposals describe editorial intentions; Spek **does not infer a new composition** when you browse a Kristal.

## Why buttons may be disabled

**Verify** and **Preview in HTML** need **both** an `article.json` and a `realizations.json`. A raw Kristal directory is not enough. Missing source/realizations, incomplete slot cardinalities and unsupported language are real blockers, not UI bugs.

If the `.pyw` starts without a visible window, launch `DIAGNOSTIC_TEMPLATES.cmd`. Errors may be logged under `%LOCALAPPDATA%\Spek\TemplateManager\launcher-errors.log`.

Next: [[127 Kristal Composition Registry]], [[Wiki Draft Workflow]], [[Troubleshooting]].
