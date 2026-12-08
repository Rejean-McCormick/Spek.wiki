# Registry-first orchestration

The permanent entry point for development is `docs/POINT_ENTREE_REGISTRES_SPEK.md`. Read it and `AGENTS.md` before creating or changing a Kristal article. Package metadata says 0.5.0; the entry point also records a later cumulative v0.8.0a1 overlay. These are different version labels, not proof of a new installed release.

| Asset | Source |
|---|---|
| 19 Arketype section/layout recipes | `template_library/wiki/composition-registry.json` and `compositions/` |
| 127 individual proposals | `kristal-ai-proposals.json` |
| 5 deep structural reviews | `kristal-structure-reviews.json` |
| Approved assignments | `kristal-assignments.json` (empty per entry-point documentation) |
| 62 recursive rhetorical templates | `template_library/rhetorical/templates/` |

The registry-first controller `scripts/orchestrer_registre_spek.py` uses the format `spek.registry-first-explicit-bridge/1.0`. It checks explicit Kristal identity, proposal, registry policy, section bindings, hashes and recursive instances. It refuses absent or guessed identities, symbolic inputs and incompatible registry policies. It is not another renderer, a template selector or an admission service. Layouts remain typed presentation primitives; rhetorical templates describe organization of supplied semantic phrases.

Reuse `scripts/piloter_agriculture_registres.py`, `scripts/realiser_composition_semantik.py` and `scripts/construire_pages_kristals.py` for the existing pilot and realization/site pipeline. A private preview or proposal is never a validated assignment or a public Wiki article. See [[Recursive-Discourse-Contracts]] and [[Agriculture-Multilingual-Pilot]].

## Snapshot sources

- `docs/POINT_ENTREE_REGISTRES_SPEK.md`
- `scripts/orchestrer_registre_spek.py`
- `template_library/README.md`
- `pyproject.toml`
