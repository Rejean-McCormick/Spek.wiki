# SemantiK Architect Integration

## Educational policy pilot — cross-repository declaration check (V11)

Spek receives reviewed claim selection, typed language realizations and citations, producing local article projections and a private site preview. It does not translate the Wikipedia dump into articles or authorize public deployment. Five targeted handoff/recursive/editorial/multilingual test files passed 48 tests on 2026-12-08.

Five supplied owner handoff files declare the same 14 shared fields, including `koa.unesco-mt1-10-repo-handoff/1.0`, branch `unesco-mt1-10`, baseline 41 concepts, 14 target locales (`en fr es de nl sv da no nn fi et af it pt`), one branch Kristal with article projections, unreviewed Wikidata candidates, `NOT_PROVEN_FOR_ALL_14`, and `CANDIDATE_INTEGRATION_ONLY`. Automatic exact match, canonical write, public upload and deployment are all false. This is field-by-field agreement of declarations, not proof that a complete branch graph, source XML extraction or 14-language runtime is available.

> **December 7 snapshot:** start with [[Registry-First-Orchestration]] for the current private registry-to-page path, [[Recursive-Discourse-Contracts]] for recursive templates and [[Agriculture-Multilingual-Pilot]] for pilot limitations. Existing examples and qualification claims retain their original scope.

**SemantiK Architect articulates explicitly selected meaning. Spek composes the supplied results.** SemantiK is not a fact selector or a page-layout engine; Spek is not a natural-language generator.

## Private exchange and failure boundaries

Recursive instances bind leaves to exact `communication_request_ref` files and distinct realization keys. A private editorial lock must preserve input identity and source obligations. SA's verifier checks the package, but not the existence or conformance of a matching GF RuntimeSet. A successful lock check is not a realization, and a valid realization is not an editorial or publication approval.

Use `compose-check` to validate an instance; `compose-dialogue` to prepare leaf dialogue; `compose-import-semantik` to import Request/Result pairs; `compose-preview` to render a private preview. The adapter checks coverage, language, sources and result identity, reusing the existing transfer rules. A missing or incompatible result blocks the affected preview rather than inviting Spek to invent prose. The historical typed article-source path remains independent.

The recipient SA contract is still `CommunicationRequest/1.0`; a generic raw v11 graph-to-SA conversion cannot be inferred from this handoff.

**Source basis (7 December snapshot):** `Spek/docs/COMPOSITION_RECURSIVE_VNEXT/11_ETAT_DU_CODE_LIVRE.md`; `Spek/spek/composition/semantik_adapter.py`; `SemantiK_Architect/docs/24_SPEK_HANDOFF_PRIVATE_CONTRACT.md`; `SemantiK_Architect/docs/26_BRANCH04_LANGUAGE_HANDOFF.md`. Source inspection only; no fresh test run.

## Existing Spek importer (shipped 0.5)

The historical prototype fixture is imported using:

```bash
python -m spek import-semantik \
  --input examples/semantik-prototype-minimal.json \
  --mapping examples/semantik-case-mapping.json \
  --out semantik-import.json
```

The importer accepts a documented `cases` shape plus an explicit mapping from case ID to phrase key/language. It preserves supplied request/runtime metadata and marks historical prototype entries **`fixture`**; the importer is not a live SemantiK invocation or a GF/PGF certification.

## Kristal Wiki pipeline (integrated local components)

1. Kristal-Manager selects public-eligible assertions; the selection authority remains upstream.
2. An upstream adapter makes an explicit `semantik.kristal-v6.communication-projection/1.0` for SemantiK. The `KristalV6Acl` validates source-reference traceability; it does **not** infer communicative obligations from raw Kristal states.
3. SemantiK's released, pinned runtime realizes short, bounded `CommunicationRequest` obligations. Its `CommunicationResult` includes coverage, source references, deterministic result ID and RuntimeSet identity.
4. The upstream integrator binds reviewed outputs to exact Spek `realization_key` values in `kristal.layout-realizations/0.1`, using `channel: semantik_architect`, `request_id` and `runtime_set_id` where applicable.
5. Spek validates `kristal.layout-article-source/0.1` and composes explicitly assigned typed slots into a **private Wiki Markdown draft**. Opening a Kristal in Spek Studio does **not** call SemantiK automatically.

The Kristal adapter described in step 2 consumes a **portable v6 communication projection**, not arbitrary state v9 JSON. A deliberate upstream mapping is required. See [[Kristal Wiki Architecture]] and [[Wiki Draft Workflow]].

## Release boundary

Input labels such as `qualified` and `reviewed` are declarations; Spek does not authenticate SemantiK release evidence, linguistic equivalence, signatures, C1/C2/C3 gates or disclosure rights. Unsupported language/RuntimeSet, missing obligations, incomplete realization keys or absent source references must **block**, never trigger a template or AI prose fallback.

See [SemantiK Architect](https://github.com/Rejean-McCormick/SemantiK-Architect), [[Realizations and Languages]] and [[Epistemic and Security Boundaries]].


## Registry status

The AI has authored 127 **preliminary editorial compositions**, five of them based on deeper source inspection. These are separate from **approved assertion selections**, qualified language realizations and state-pinned `kristal-assignments.json` records (currently empty). No SemantiK RuntimeSet qualification or public Wiki is implied by the proposals. See [[127 Kristal Composition Registry]].
