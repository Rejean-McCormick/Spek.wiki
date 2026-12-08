# Recursive discourse contracts

The November 3 change adds declared rhetorical moves, paragraph groups and a directed acyclic graph of declared discourse relationships to the 62 recursive templates. Explicit SemantiK transition slots are available in four models. Spek does not generate connective prose, paraphrase the source or verify semantic truth of the declared relations.

`discourse-audit` and `compose-source-check` are inspection and validation surfaces documented in the changelog. The local code includes `spek/composition/discourse.py` and guardrail tests in `tests/test_discourse_models.py`. A source-reference presence test on the Agriculture v11 graph is not GF/PGF realization or publication authorization.

The November 23 candidate interface adds namespace-scoped KQ/KP references and Q/P crosswalks for 13 target languages, in a read-only documentary/precheck or derived-index role. No implicit mapping promotion, activation or fallback follows. Use the native owner contracts and the later multilingual architecture; its target does not certify implementation coverage.

See [[Registry-First-Orchestration]] and [[SemantiK-Integration]].

## Contract anatomy and editorial review

Each of the 62 rhetorical definitions declares a `spek.discourse-model/1.0` model. It is an adaptation of rhetorical research, not a certification of RST, PDTB, Toulmin or Walton annotation.

| Field | Constraint | Meaning |
|---|---|---|
| `relation_tag` | Matches the existing rhetorical contract (or historical `structural.*`) | No silent change of relation |
| `focus_slot` | Declared slot | Focal movement |
| `moves[]` | One move per slot, in order | Function, nuclearity, paragraph and visual role |
| `links[]` | Directed acyclic graph toward focus | Declared support/contrast etc., not validated inference |
| `paragraph_groups[]` | Exact ordered partition | Paragraph boundaries, not new sentences |
| `cohesion` | Explicit SemantiK realizations only | No inferred connective or rewrite |
| `semantic_review` | Critical questions / warnings | Editor's evidence obligations |

In the Toulmin compact model, grounds support claim, warrant legitimates the inference, backing supports the warrant, qualifier and rebuttal delimit the assertion. Structural validation cannot tell whether the grounds truly support the conclusion. Four templates (`toulmin-compact`, `rst-concession`, `rst-cause`, `pdtb-temporal-precedence`) allow an optional explicit `bridge` relation slot. Each requires a distinct realization key and an authorized communication request; a template name cannot manufacture "therefore" or "however".

The editor declares source-linked facts and relations; SemantiK realizes approved typed communication requests; Spek checks structure and composes immutable supplied text. Publication is a separate owner decision.

**Source basis (7 December snapshot):** `Spek/docs/COMPOSITION_RECURSIVE_VNEXT/14_GRAMMAIRE_DU_DISCOURS.md`; `Spek/spek/composition/discourse.py`; `Spek/tests/test_discourse_models.py`. Source inspection only; no fresh test run.

## Snapshot sources

- `CHANGELOG.md`
- `spek/composition/discourse.py`
- `tests/test_discourse_models.py`
- `docs/MULTILINGUE_ARCHITECTURE.md`
