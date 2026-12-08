# Rendering and Semantic Fidelity — 0.2

Spek's editorial form must never cause a loss of scientific identity. Since v0.2, rendering proceeds from a single typed, language-specific projection: **`SpekDocument`** (`spek.document/0.2`).

## Accessibility and representation (source FR)

> Source: `docs/COMPOSITION_RECURSIVE_VNEXT/05_RENDU_ET_ACCESSIBILITE.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Sorties

- **HTML** : titres structurants, paragraphes, listes, `<figure>` et notes selon le rôle de surface ; CSS à variables dont `--brand-primary: #1E6864`. Les composants répétés ne génèrent pas nécessairement une boîte chacun.
- **Markdown GitHub Wiki** : titres de vrai niveau seulement, texte en gras pour emphase, listes lisibles ; supprimer métadonnées et empreintes du contenu public. Vérifier l'absence de HTML brut secret.
- **LaTeX/PDF** : éléments correspondants (paragraphes, emphase, environnements de listes), sans tronquer des qualifications et sans supposer que la mise en colonnes est toujours réalisable en petit format.
- **Écran étroit et impression** : passage `two_column` → `stack` sans modifier contenu, ordre ni portée.

### Invariants d'accessibilité

- Un `h1` pour le titre du document, niveaux de sections cohérents et ancres stables ; pas d'utilisation de `<strong>` comme seul moyen d'exposer un vrai chapitre.
- Liens de sommaire navigables au clavier, focus visible, contraste suffisant avec `#1E6864`.
- Les comparaisons ont un ordre de lecture linéaire, même en colonnes ; les preuves numérotées exposent leur ordre logique au lecteur d'écran.
- Aucune preuve ou limite rendue uniquement par la couleur ou par une icône.
- Les textes alternatifs factuels, s'il y en a, sont soumis à la même contrainte de réalisation/approbation ; Spek ne doit pas inventer de faits dans `alt`.
- Une bascule « vue technique » appartient à l'atelier **privé**, jamais à l'HTML destiné à publication.

### Exposition des détails d'implémentation

Dans les pages lecteur, bannir les formes `referent:`, `urn:...`, `string:`, `layout-id@version`, les chemins locaux, les hash et les clés d'obligation. Les tests doivent scanner les sorties **entières**, y compris attributs, commentaires, JavaScript inline et données sérialisées, sans supposer qu'un élément `display:none` protège quoi que ce soit.

## One model, multiple readers

```text
validated source + realizations + layout contracts
                         |
                         v
            project_document(model, lang)
                         |
                   SpekDocument
              /          |           \
           HTML         PDF         XeLaTeX
                         |
                  document.json
```

Every unit has the same `id`, `kind`, epistemic or evidence `status`, `evidence_refs`, optional `locator`, and realized text in the three renderers. This is a presentation-level consistency guarantee; it does not certify a Kristal state or prove translation equivalence.

The generated `fr/document.json`, `en/document.json`, and `it/document.json` make the typed projection independently inspectable. All generated files are inventoried in `manifest.json` using SHA-256.

## Readability

- Result cards group multiple evidence references rather than scattering a single third card.
- Comparison criteria carry a single label (not `Criterion: Criterion ...`).
- PDF traceability blocks stay together; the French sample no longer creates an almost-empty third page in the tested environment.
- Language-specific HTML pages offer PDF, LaTeX and JSON links when those files exist.
- All interface labels are localized in FR/EN/IT, including provenance labels.

## Fonts

The PDF generator never silently falls back to built-in Helvetica. It uses installed TrueType fonts and checks Unicode glyph coverage before rendering. On Windows it tries Segoe UI or Arial. Override with `SPEK_FONT_REGULAR` and `SPEK_FONT_BOLD` paths when necessary. For instructions, see `docs/FONTS.md` in the source repository. Fonts are not bundled.

## Repeatable verification

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
python -m spek build --out dist --formats html,pdf,tex
python -m spek verify-site dist
```

The test suite checks the semantic slots against all renderers, PDF extraction and paging, Unicode refusal behavior, localization, manifest integrity and protected publication boundaries.

## Separate Wiki Markdown channel

The optional `build-wiki` overlay consumes validated Spek article/realization inputs and composes **private Markdown pages**, with a separate SHA-256 draft manifest. It does **not** claim visual or file parity with the shipped HTML/PDF/TeX `SpekDocument` renderer, nor does it produce a public Wiki automatically. See [[Wiki Draft Workflow]].

## Release boundaries

The code remains an experimental derived publishing adapter. No canonical mutations, state activation, cross-language certification, or public publishing rights are implied by a successful build.

## New in 0.3

The per-card [[Source Explorer]] presents the same source identities as structured HTML, with optional validated word annotations. When annotations are absent, only the surface tokens are shown; morphology is never inferred. The richer projection is now `spek.document/0.3` and existing PDF/LaTeX traceability is retained.
