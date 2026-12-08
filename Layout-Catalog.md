# Layout Catalog

> **December 7 snapshot:** start with [[Registry-First-Orchestration]] for the current private registry-to-page path, [[Recursive-Discourse-Contracts]] for recursive templates and [[Agriculture-Multilingual-Pilot]] for pilot limitations. Existing examples and qualification claims retain their original scope.

Spek 0.5.0 ships **eight reusable editorial layouts**. The authoritative versioned, typed contracts live in `layouts/*.json` in the main Spek repository; cardinalities and allowed kinds are checked by the compiler. These contracts are shared by HTML, PDF and XeLaTeX rendering.

| Layout ID | Purpose | Typical structure |
| --- | --- | --- |
| `result-card` | Finding with boundaries | Claim, conditions, evidence, uncertainty, optional implications |
| `argument-map` | Explicit reasoning | Thesis, premises, inference, conclusion, objections |
| `comparison` | Two approaches against criteria | Topic, criteria, approaches A/B, synthesis, limitations |
| `concept-card` | Explain a concept | Definition, examples/counterexamples, context, limits |
| `learning-path` | Guided learning or procedure | Objective, prerequisites, ordered steps, reflection, limits |
| `evidence-comparison` | Compare distinct source perspectives | Question, sources A/B, perspectives, synthesis, limits |
| `observation-inference` | Separate observation from explanation | Observations, interpretation, verification, limits |
| `chronology` | Document ordered events | Context, events, optional interpretation, limits |

The precise required/optional slots and per-slot cardinalities **must be read from each layout contract**; this overview is not a substitute for the JSON schemas. For example, a `result-card` requires explicit evidence links, while a `chronology` must not invent causality between adjacent events.

## Which layout for a Kristal Wiki page?

The Wiki integration records 19 Arketype profiles with preferred and admitted layouts in `template_library/wiki/archetype-profiles.json`. It **does not add new slot rules** or derive scientific facts from a page template. A single article can contain several compatible sections.

See [[Wiki Templates by Archetype]] and [[Wiki Draft Workflow]]. The current Spek library contains **19 specifications for specialized layouts**, not yet implemented; they require a tested renderer before use. See [[Five Structural Reviews]] and [[Template Library and AI Compositions]].

## Implementing new layouts

A JSON contract alone is not an executable layout. Its rendering, localization, negative tests, semantic traceability and cross-format consistency must be implemented and reviewed. See [[Layout Authoring]].
