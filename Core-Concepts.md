# Core Concepts

## Canonical state

Kristal's canonical knowledge has upstream governance. Spek neither rewrites nor replaces it; compilation starts from a **derived editorial projection**.

## Semantic unit

A stable identifier, type (`claim`, `premise`, `qualification`, etc.), epistemic status and optional evidence references. Units remain identifiable in output HTML.

## Realization

A localized short expression bound by `realization_key`, `language`, and declared qualification state. SemantiK Architect can supply these through an explicit upstream bridge; the shipped demo uses manually prepared fixture sentences. The optional Wiki integration accepts frozen qualified declarations but does not itself invoke SemantiK.

## Layout

A versioned, typed contract describing allowed information and cardinality. The layout produces **reading order and visual hierarchy**, while semantic units carry the subject matter. Layouts are not scientific evidence.

## Spek sheet and article

A **Spek sheet** is a rendered section such as a result card. A larger article is an ordered composition of sheets; it need not mimic long prose to explain a finding, method, argument, or comparison.

## Build artifact

HTML, PDF, and XeLaTeX are derived representations. Their manifest records source/realization/layout fingerprints and output checksums.

## Publication versus activation

Local build, language verification, scientific review, disclosure authorization, public deployment and Kristal activation are distinct, governed actions. Neither CI success nor a `production_candidate` manifest permits skipping the upstream gates.

## Arketype profile and Wiki page

An Arketype profile is a content-structure compatibility choice, **not** a new Spek layout contract. In the optional Wiki extension it constrains which of the eight Spek layouts may appear in a page. Spek assembles the selected sections into GitHub Wiki Markdown only after the upstream owner has supplied typed units and realizations. See [[Wiki Templates by Archetype]].


## AI-authored composition versus approved assignment

The 19 reusable editorial compositions and 127 preliminary Kristal plans are **authored by the AI outside Spek**. Spek reads and displays them, but it does not infer them or consider them authorization. A separate approved assignment would pin an exact source state, selected assertions and layout bindings. Currently no such per-Kristal assignment has been approved. See [[127 Kristal Composition Registry]].
