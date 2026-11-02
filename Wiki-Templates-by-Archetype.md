# Wiki Templates by Arketype

**Contract:** `spek.wiki-archetype-templates/1.0` in the Spek Wiki integration; historical unmodified Spek 0.5 checkouts did not include it.

Arketype supplies a structural vocabulary for the **AI-authored editorial decision**; Spek describes **how that content can be represented** with typed slots. A profile is a compatibility constraint, not a replacement for the actual eight Spek `layouts/*.json` contracts.

## Registry — all 19 Arketype profiles

| Arketype | Preferred Spek layout | Admitted section layouts |
| --- | --- | --- |
| `carte-jalons-preuves` | `chronology` | `chronology`, `result-card`, `argument-map` |
| `compilation-collection` | `concept-card` | `concept-card`, `evidence-comparison`, `chronology` |
| `composition-hybride` | `result-card` | `result-card`, `argument-map`, `comparison`, `concept-card`, `learning-path`, `evidence-comparison`, `observation-inference`, `chronology` |
| `deposition-temoignage` | `evidence-comparison` | `evidence-comparison`, `chronology`, `observation-inference` |
| `diagnostic-causal` | `observation-inference` | `observation-inference`, `argument-map`, `result-card` |
| `dossier-suivi` | `chronology` | `chronology`, `result-card` |
| `etat-systemes` | `observation-inference` | `observation-inference`, `result-card`, `comparison` |
| `federation-topologie` | `comparison` | `comparison`, `concept-card` |
| `interpretations-couches` | `evidence-comparison` | `evidence-comparison`, `comparison`, `argument-map` |
| `invariant-theorie` | `argument-map` | `argument-map`, `result-card`, `observation-inference` |
| `memoire-recherche` | `result-card` | `result-card`, `evidence-comparison`, `observation-inference` |
| `modele-multiplexe` | `comparison` | `comparison`, `concept-card`, `evidence-comparison` |
| `parcours-pedagogique` | `learning-path` | `learning-path`, `concept-card` |
| `procedure-protocole` | `learning-path` | `learning-path`, `observation-inference` |
| `referentiel-semantique` | `concept-card` | `concept-card`, `comparison` |
| `registre-evenementiel` | `chronology` | `chronology`, `observation-inference` |
| `simulation-transition` | `chronology` | `chronology`, `comparison`, `result-card` |
| `taxonomie-classification` | `concept-card` | `concept-card`, `comparison` |
| `univers-oeuvres-medias` | `concept-card` | `concept-card`, `chronology` |

**Important:** `preferred_layout` is a proposal, not a force-fill instruction. The source supplies the ordered sections. If a required slot is absent or the unit kind/evidence cannot satisfy the chosen layout, Spek rejects the draft instead of manufacturing facts or reclassifying evidence.

## One Kristal, several sections

An article source may contain several sections using different admitted layouts. For example, a `diagnostic-causal` page might present `observation-inference` and later `result-card` **only when both sections are supported by actual, selected input units**. Spek does not infer the article plan from a folder name.

## Specialist domains

Taxonomies, topology, mathematical notation, graph relationships and similar specialized material may not be faithfully communicated by any of the current eight general-purpose layouts. The correct remedy is a **new versioned Spek layout and tested renderer**, not squeezing the input into a misleading card.

## Where profiles live

In the integrated Spek package:

- `Spek/template_library/wiki/archetype-profiles.json` — compatibility table for 19 archetypes.
- `Spek/template_library/wiki/archetype-binding.example.json` — per-Kristal binding example.
- `Spek/template_library/wiki/composition-registry.json` and `compositions/` — 19 reusable candidate recipes.
- `Spek/template_library/wiki/kristal-ai-proposals.json` — 127 preliminary Kristal-specific plans.
- `Spek/template_library/wiki/kristal-assignments.json` — approved-assignment register, currently empty.
- `Spek/docs/KRISTAL_WIKI_TEMPLATES.md` — implementation details.

List what the installed CLI admits:

```powershell
python -m spek list-wiki-templates
```

See [[Layout Catalog]], [[Kristal Wiki Architecture]] and [[Wiki Draft Workflow]].


## From archetype hint to a real Kristal plan

The **AI**, not Spek, authors the editorial combination for each Kristal. The 127 proposals are in [[127 Kristal Composition Registry]], and five of them have deeper reviews in [[Five Structural Reviews]]. The preferred layout in this table is only an admissibility hint: **Spek never automatically promotes it into an assignment**.
