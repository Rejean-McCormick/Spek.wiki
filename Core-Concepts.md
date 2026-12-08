# Core Concepts

## Recursive contract and discourse templates (source FR)

> Source: `docs/COMPOSITION_RECURSIVE_VNEXT/11_ETAT_DU_CODE_LIVRE.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Contrat normatif de cette version

- Définitions : `spek.template-graph/1.0`, sous `template_library/<category>/templates/<template>.json` ; références exactes comme `rhetorical.evidence@1.0.0`.
- Instances : `spek.composition-instance/1.0`, avec `authority: editorial_bindings_explicit_not_approved`, `instance_id`, `template_ref`, `bindings` et éventuellement `presentation`.
- Les bindings textuels portent `node_type: text_slot`, `realization_key` et `communication_request_ref` (référence à un fichier, pas une autorisation de faits).
- Les enfants portent `node_type: template_ref` ; les répétitions portent `node_type: repeat`, une référence exacte et `instances` explicitement énumérées.
- Seul `join_mode: block` est accepté. `inline-safe` est refusé : Spek ne fusionne pas grammaticalement des fragments incomplets.
- Limites codées : profondeur de résolution **8**, nœuds résolus **2 000**, répétitions **100**, fichiers de définition **2 Mo**. Les valeurs ne sont pas élevées par les entrées.

### Mise à jour du 3 novembre 2026 — Modèles discursifs par template

- Les **62 contrats rhétoriques** disposent désormais de `discourse_model: spek.discourse-model/1.0` (mouvements, dépendances acycliques, point focal, paragraphes, contraintes de transitions).
- Les modèles `toulmin-compact`, `rst-concession`, `rst-cause` et `pdtb-temporal-precedence` acceptent un slot de liaison `bridge` facultatif **réalisé explicitement par SemantiK**.
- Le plan de dialogue privé indique fonction, nuclearité et groupe de paragraphe, sans ajouter de fait ni de connecteur.
- Commandes : `discourse-audit` et `compose-source-check` ; accès graphique à l’audit des mouvements rhétoriques.
- **Aucune qualification sémantique des liens** : le graphe structurel validé n'est pas une démonstration argumentative.
- Vérification d’existence de référence effectuée sur le graphe v11 réel d’Agriculture ; **aucune réalisation GF/PGF réelle** obtenue.

Voir 14 (`docs/COMPOSITION_RECURSIVE_VNEXT/14_GRAMMAIRE_DU_DISCOURS.md`) et 15 (`docs/COMPOSITION_RECURSIVE_VNEXT/15_SOURCES_REELLES_ET_LIMITES_SEMANTIK.md`).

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

An Arketype profile is a content-structure compatibility choice, **not** a new Spek layout contract. In the historical Wiki extension it constrained the eight original layout contracts. The current registry-first path additionally binds explicit specialized layouts and recursive rhetorical instances; a template model does not prove renderer coverage or approved assignment. Spek assembles the selected sections into GitHub Wiki Markdown only after the upstream owner has supplied typed units and realizations. See [[Wiki Templates by Archetype]].


## AI-authored composition versus approved assignment

The 19 reusable editorial compositions and 127 preliminary Kristal plans are **authored by the AI outside Spek**. Spek reads and displays them, but it does not infer them or consider them authorization. A separate approved assignment would pin an exact source state, selected assertions and layout bindings. Currently no such per-Kristal assignment has been approved. See [[127 Kristal Composition Registry]].
