# Wiki Draft Workflow — Spek + SemantiK + Arketype

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Spek Studio uses explicit proposed/reviewed source and composition state; source verification gates the structural preview. The rendered HTML and desktop header expose a local separate-tab launcher, not publication rights. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


> **December 7 snapshot:** start with [[Registry-First-Orchestration]] for the current private registry-to-page path, [[Recursive-Discourse-Contracts]] for recursive templates and [[Agriculture-Multilingual-Pilot]] for pilot limitations. Existing examples and qualification claims retain their original scope.

This guide concerns the **integrated Spek Wiki/Arketype package**, not an unmodified historical Spek 0.5 checkout. The 127 AI proposals are **not** direct `build-wiki` inputs and cannot bypass the approved content hand-off.

## Before building: select a reviewed plan

Inspect the 127 proposals through [[127 Kristal Composition Registry]] and the source-based analysis through [[Five Structural Reviews]]. The **AI-authored composition** determines which parts belong in which templates. A proposal does not make the source publishable, and the 19 proposed specialized templates are not executable yet.

## Inputs for one selected Kristal

- `article.json`: a **derived** `kristal.layout-article-source/0.1` with explicit, already selected semantic units, evidence and ordered sections.
- `realizations.json`: `kristal.layout-realizations/0.1`, with the short expressions generated upstream by SemantiK Architect and bound to the keys expected by the article. For a real build, every used key declares SemantiK channel, qualification and runtime/request metadata.
- `archetype.json`: a typed, explicit `spek.wiki-archetype-binding/1.0` identifying an admitted Arketype slug (used in the collection orchestration).
- `state-snapshot.json`: the pinned v9 metadata provided for cross-checking a real source reference. This is **not** an independent JCS rehash or C1/C2 proof.

The current Spek package does **not** automatically produce all these files from raw Kristal assertions simply by opening a Kristal in the Studio. A trusted upstream adapter is required, including a v6-compatible SemantiK communication projection and a real RuntimeSet capable of the selected utterances.

## Discover admissible templates

From the **Spek** root after installing the overlay:

```powershell
python -m spek list-wiki-templates
```

See [[Wiki Templates by Archetype]] for the exact 19-profile matrix.

## Non-publishable demonstration

```powershell
python -m spek build-wiki --source examples/article.json --realizations examples/realizations.json --archetype composition-hybride --slug spek-demo --language fr --out C:\private\spek-wiki-demo --demonstration
python -m spek verify-wiki C:\private\spek-wiki-demo
```

The resulting `Home.md`, `_Sidebar.md`, `Kristal-spek-demo.md` and `manifest.json` are **fixtures** for local inspection. They cannot be treated as a publication candidate for actual Kristals.

## Real, preapproved input preflight (not public publication)

```powershell
python -m spek build-wiki --source C:\private\kristal-ai\article.json --realizations C:\private\kristal-ai\realizations.json --archetype modele-multiplexe --slug kristal-ai --language fr --state-snapshot C:\private\kristal-ai\state-snapshot.json --out C:\private\wiki-ai-draft
python -m spek verify-wiki C:\private\wiki-ai-draft
```

The example paths and archetype are **illustrative CLI inputs, not an approved projection for Kristal-AI**, and only work when real files satisfy the chosen layout. The renderer rejects missing required slots, unqualified/mismatched realization metadata or unsupported sections; it does **not** invent a result.

## Collection draft via Kristal-Manager / kristal-public

In a local Manager + SemantiK + Spek installation, the Manager's publication panel provides a Spek Wiki composition action. Its private input bundle is expected to contain one folder per **C3-indexed slug**, with `article.json`, `realizations.json` and `archetype.json`. The `kristal-public` aggregation script checks that every indexed Kristal is accounted for and creates `Home.md`, `_Sidebar.md`, one `Kristal-<slug>.md` per entry, and a `manifest.json` tied to an explicit repository revision.

A *local* generated collection is still **PRIVATE_NOT_PUBLISHED** and does not prove authorization. The collection script will not push Git or publish the separate Wiki repository.

## Publication is a separate authorized step

1. Independently verify canonical identity/integrity, C1/C2/C3 permissions, SemantiK RuntimeSet release and disclosure/linguistic review.
2. Review the exact Markdown pages and any sensitive rendered prose/links.
3. Enable and initialize the target GitHub Wiki if necessary.
4. Explicitly push **only the approved pages** to `Rejean-McCormick/kristal-public.wiki.git`; the Spek documentation Wiki is a different repository.
5. Check the actual GitHub Wiki URL and the pinned public revision; do not treat an offline Markdown draft as a live site.

See [[Publishing the Wiki]], [[Epistemic and Security Boundaries]] and [[Kristal Wiki Architecture]].


## Current completion status

As of 2 November 2026, there are 127 preliminary AI compositions but **zero approved state-pinned assignments**. Five source structures were inspected, 122 still await detailed source review, and 19 specialized layout designs remain specifications rather than renderers. No completed 127-Kristal Wiki generation or public push is claimed here.
