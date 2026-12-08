# Standalone Architecture

**Spek is an independent local-first publishing product**, not a Konstellation plug-in. It needs only Python and local article/realization/layout files. Optional connectors can import data from separate Kristals, Konstellation or other source systems.

Knowledge authority remains upstream. Spek accepts explicitly mapped reader-visible exports, composes typed layouts, and produces derived publications. It never commits to a Kristal state or grants publication approval.

```text
Kristal A  ─┐
Kristal B  ─┼─→ approved export / Spek native input ─┐
Other APIs ─┘                                        │
Konstellation → ResultSet 0.2 → Spek bridge adapter ─┤
                                                     ↓
SemantiK Architect ───────┐            Spek Document Model
                          ├──→ short expressions → layouts → HTML/PDF/LaTeX
Preconstructed AI text ──┘            + Source Explorer
```

**One channel per phrase:** `semantik_architect` OR `ai_preconstructed`; legacy v0.3 fixtures remain labeled `legacy`. A static publication can carry provenance, but cannot automatically enforce a remote reader policy.

See [Source Connectors](Source-Connectors) and [Language Channels](Language-Channels). More precise source code: `docs/STANDALONE_AND_CONNECTORS.md`.

## Registry-first and recursive composition: two layers, one authority boundary

The existing typed-layout article path remains available. The recursive engine expands exact versioned template references into an explicit tree of editorial bindings; it does not infer a template from facts or choose which assertions to communicate. The library registry contains proposals and definitions, not approved publications.

| Layer | Implementation | Responsibility |
|---|---|---|
| Template expansion | `spek/composition/engine.py` | Strict graph/instance validation and bounded recursive expansion |
| Discourse model | `spek/composition/discourse.py` | Declared moves, links and paragraph groups; structural checks only |
| Source binding | `spek/composition/source_binding.py` | Bind selected source material; no canonical mutation |
| Editorial lock | `spek/composition/editorial_lock.py` | Private editorial exchange, not approval |
| Language import | `spek/composition/semantik_adapter.py` | Explicit Request/Result pair checks; no generation |
| Preview | Composition commands | Private HTML/Markdown from supplied results |

Definitions use `spek.template-graph/1.0`; instances use `spek.composition-instance/1.0` with explicit unapproved editorial authority. Only `join_mode: block` is accepted. Limits documented by the owner: depth 8, 2,000 resolved nodes, 100 repetitions and 2 MB definition files. Missing text, duplicated realization keys or implicit inline fusion are not repaired by generating fallback prose.

See [Recursive Discourse Contracts](Recursive-Discourse-Contracts) and [SemantiK Integration](SemantiK-Integration).

**Source basis (7 December snapshot):** `Spek/docs/COMPOSITION_RECURSIVE_VNEXT/11_ETAT_DU_CODE_LIVRE.md`; `Spek/spek/composition/engine.py`; `Spek/spek/composition/discourse.py`; `Spek/spek/composition/source_binding.py`; `Spek/spek/composition/editorial_lock.py`; `Spek/spek/composition/semantik_adapter.py`; `Spek/spek/composition/commands.py`. Source inspection only; no fresh test run.

## Optional Kristal Wiki orchestration

Spek remains a standalone publishing product; in a Kristal deployment it is an invoked presentation component, **not** a subordinate knowledge authority. Arketype selects compatible editorial profiles, SemantiK supplies bounded language realizations, and the Manager coordinates eligibility and public deployment. None of these services are implicitly invoked by the shipped Spek 0.5 command `build`. See [[Kristal Wiki Architecture]].
