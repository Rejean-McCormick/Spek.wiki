# 127 Kristal Composition Registry

> **December 7 snapshot:** start with [[Registry-First-Orchestration]] for the current private registry-to-page path, [[Recursive-Discourse-Contracts]] for recursive templates and [[Agriculture-Multilingual-Pilot]] for pilot limitations. Existing examples and qualification claims retain their original scope.

**This is an AI-authored editorial proposal register, not an automatic Spek classifier or a registry of approved releases.** It was built from the `scan-20261102-151729-edac94.zip` Manager inventory and subsequently revised using five supplied portable-state snapshots.

## Coverage and status

| Source basis | Number | What is justified | What is not justified yet |
| --- | ---: | --- | --- |
| Manager inventory and declared structure | 127 | Individual preliminary documentary proposals, planned section sequence, rationale and compatibility constraints | Verified source-to-section assertion selection; publication eligibility |
| Portable v8 states examined in detail | 5 | Observed assertion positions and structure-specific template needs | Canonical JCS verification, SemantiK realization, approved release |
| Remaining Kristals | 122 | Preliminary proposals from metadata only | Detailed source-based optimization |
| Approved per-Kristal compositions | **0** | No approved assignments presently exist | No automatic public Wiki generation |

The 19 Arketype-based reusable recipes are **design candidates**, not mandatory one-size-fits-all plans. For source-inspected Kristals, the deeper review takes precedence over any generic recipe that would distort the structure.

## Exact files in the Spek repository

| File | Purpose |
| --- | --- |
| `template_library/wiki/kristal-ai-proposals.json` | **127 provisional individual plans**, selected by the AI, with reasons and missing layout types |
| `template_library/wiki/kristal-structure-reviews.json` | Detailed read-only source reviews for five Kristals, with original-file SHA-256 and observed assertion positions |
| `template_library/wiki/composition-registry.json` | Index of **19 reusable Arketype recipes** |
| `template_library/wiki/compositions/*.json` | Ordered sections and layout contracts for each reusable recipe |
| `template_library/wiki/kristal-assignments.json` | **Empty** — reserved for explicitly confirmed, state-pinned assignments |
| `template_library/wiki/specialized-template-designs.json` | **19** additional layout designs **not yet implemented** |
| `template_library/wiki/CATALOGUE_REVUE_STRUCTURELLE_127.html` | Local visual catalog of the 5 deep reviews and 122 provisional cases |

## How to inspect the register

1. Launch Spek Studio with `START_SPEK.bat` or `Spek_Template_Manager.pyw`.
2. In the left tree navigate to **Template library → wiki → Kristals · proposed compositions (127)**.
3. Select a Kristal. The right panel describes the proposed section order, source basis, rationale, missing specialized layouts and current qualification limits.
4. If you also have its local canonical folder, use **Open a Kristal…**. This can display the matching explicit proposal and compare supported raw file hashes. It does **not** promote it to an approved assignment.

Spek is a **reader/executor of explicit editorial instructions**. It does not choose templates from file names, graph patterns or guessed archetypes. Only the AI study and subsequent review can change these proposals.

## Why are assignments not filled automatically?

The Manager's inventory describes declared structure but does not provide all underlying assertions for 122 Kristals. The five deeper studies still lack approved assertion selection, resolved slot bindings and executable specialized layouts. A reviewed per-Kristal assignment must pin an exact state and source evidence, and should be accepted by the responsible publication authority. A preliminary proposal is not that artifact.

## Next step: acquire only needed source data

From the Spek repository, create a read-only manifest of local Kristals:

```powershell
py -3 scripts\exporter_sources_pour_analyse_ia.py --root C:\mycode\Kristal\locals --out C:\mycode\Kristal\RAPPORTS-SPEK
```

After reviewing what may be shared, add `--include-content` to export selected readable source JSON. **Inspect any resulting ZIP for sensitive information before sharing.** Spek does not send this material anywhere by itself. See [[Five Structural Reviews]] and [[Epistemic and Security Boundaries]].
