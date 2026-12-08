# Layout Authoring

A Spek layout is a versioned contract for **what typed information can be represented**, not a generic request to write prose. Layouts may arrange content, but may not select Kristal assertions or fill missing evidence or uncertainty.

## Recursive rendering structure (source FR)

> Source: `docs/COMPOSITION_RECURSIVE_VNEXT/05_RENDU_ET_ACCESSIBILITE.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Trois hiérarchies séparées

1. **Composition** : parent/enfant et ordre des slots ; sans incidence directe sur les balises HTML.
2. **Rhétorique** : thèse, preuve, opposition, synthèse, précaution ; rôle communicatif, pas nécessairement un titre.
3. **Document sémantique** : niveaux réels des sections pour lecteurs d'écran, sommaire et navigation (`h1`…`h6`).

Le renderer respecte les trois. Un `heading` logique de template peut devenir une phrase principale visible en gras **seulement si** sa politique de présentation le prescrit et si le vrai document conserve une structure de titres accessible.

### Propriétés de rendu proposées

```json
{
  "visual_role": "lead_sentence",
  "surface": "paragraph",
  "emphasis": "strong",
  "show_template_label": false,
  "show_slot_label": false,
  "join_mode": "block",
  "layout_variant": "flow"
}
```

Exemple non normatif. Valeurs proposées : `visual_role ∈ {section_heading, lead_sentence, paragraph, supporting_sentence, qualification, caption, hidden_navigation_label}`. `layout_variant ∈ {flow, two_column, stack, compact_list, timeline}` selon la famille et le format. Les valeurs doivent être versionnées et validées ; pas de CSS libre dans des contrats importés.

### Politique d'affichage par défaut

| Élément interne | Surface lecteur par défaut | Détail interne visible ? |
| --- | --- | --- |
| Document Wiki | Titre principal et sommaire accessibles | Non |
| Groupe rhétorique `argument` | Bloc narratif sans carte superflue | Non |
| Thèse | Première phrase saillante | Non |
| Trois preuves | Trois énoncés/liste compacte, ordre prescrit | Non |
| Objection | Phrase/encadré explicite, non escamotable | Non |
| Incertitude | Qualification visible | Non |
| Référence source autorisée pour divulgation | Lien éditorial compréhensible | Identifiants techniques non exposés |
| `source_digest`, `runtime_set`, `request_id`, `local_path` | Aucun | Jamais, même dans le DOM caché |

## Contract example

```json
{
  "format": "kristal.editorial-layout/0.1",
  "id": "result-card",
  "version": "1.0.0",
  "slots": {"claim": {"allowed_kinds": ["claim"], "min": 1, "max": 1}}
}
```

This is a shortened illustration, not a full layout. Use the eight complete definitions in `layouts/*.json` as the authoritative contracts.

## Safe authoring process

1. Define the reader question and the intended semantic structure.
2. Declare typed slots, minimum/maximum cardinalities and ordering.
3. Keep evidence, limitations, applicability, objections and provenance visible.
4. Implement each admitted renderer in `spek/render.py` and translations in `spek/locale.py`.
5. Supply fixture data and negative tests for missing/extra/wrong-kind slots.
6. Compare the trace and reading order across HTML, PDF, XeLaTeX and `document.json`.
7. When supporting the optional Wiki extension, extend `spek/wiki.py` and register the layout under an explicit Arketype profile only when applicable.

## Archetypes are not layouts

An **Arketype** identifies a content-structure profile; a **Spek layout** defines typed reader presentation slots. The optional Wiki profile registry only maps compatibility (`preferred_layout`, `allowed_layouts`). It does not copy, weaken or replace Spek's contracts. A layout is never allowed to manufacture an assertion in order to satisfy a slot.

See [[Wiki Templates by Archetype]] and [[Epistemic and Security Boundaries]].

## Versioning and current implementation

Breaking semantic/cardinality changes require a new layout version. Spek 0.5.0 has eight explicit implemented layouts; an arbitrary JSON layout does **not** become automatically renderable. The Wiki Markdown renderer is available only after installing the separate integration overlay.
