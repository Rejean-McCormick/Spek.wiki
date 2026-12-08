# Local Build and Verification

## Independent snapshot check — V11

On 2026-12-08 five targeted tests files (UNESCO handoff, SemantiK transfer, recursive composition, editorial previews v14, private multilingual) passed 48 tests in Linux. These tests do not qualify real GF language realizations, editorial review, complete renderer behavior, actual private content or public deployment.

## Recursive execution and remaining gates (source FR)

> Source: `docs/COMPOSITION_RECURSIVE_VNEXT/11_ETAT_DU_CODE_LIVRE.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Exemples exécutables

Les exemples sont dans `docs/COMPOSITION_RECURSIVE_VNEXT/exemples/`.

```powershell
cd C:\mycode\Spek_Semantic-publishing\Spek

py -3 -m spek compose-check --instance docs\COMPOSITION_RECURSIVE_VNEXT\exemples\wiki-deux-arguments-six-preuves.instance.json

py -3 -m spek compose-dialogue --instance docs\COMPOSITION_RECURSIVE_VNEXT\exemples\wiki-deux-arguments-six-preuves.instance.json --language fr --out C:\Temp\spek-dialogue-prive.json

py -3 -m spek compose-preview --instance docs\COMPOSITION_RECURSIVE_VNEXT\exemples\wiki-deux-arguments-six-preuves.instance.json --realizations docs\COMPOSITION_RECURSIVE_VNEXT\exemples\wiki-fractal-realizations-FICTIVES.json --language fr --out C:\Temp\spek-aperçu-vnext
```

**Important :** les phrases de `wiki-fractal-realizations-FICTIVES.json` sont des *fixtures rédigées manuellement* uniquement pour illustrer le rendu. Ce ne sont pas des phrases produites par SemantiK, encore moins des assertions de Kristals réels.

Pour vérifier de véritables résultats SemantiK déjà produits :

```powershell
py -3 -m spek compose-import-semantik --instance chemin\composition.instance.json --requests-dir chemin\requests --results-dir chemin\results --language fr --out C:\Temp\realizations-vnext-prive.json
```

Les fichiers `requests/<nom>.json` doivent correspondre aux références **explicitement fournies** dans l'instance. La commande refuse les résultats non conformes et ne publie rien.

### Toujours à faire avant l'objectif Wiki complet

1. Réaliser l'analyse canonique approfondie des **122 Kristals** restants et soumettre les choix éditoriaux aux contrôles externes (le registre contient 127 propositions, non 127 assignations approuvées).
2. Produire et approuver les `CommunicationRequest` propres aux feuilles et aux assertions sélectionnées. Spek ne les déduit pas.
3. Installer un **RuntimeSet GF/PGF complet et qualifié**, puis connecter sa réalisation directe au moteur récursif. L'import de résultats existants est opérationnel ; **l'appel runtime vNext direct n'est pas inclus**.
4. Qualifier les blocs et sorties documentaires de bout en bout, puis étendre le rendu récursif aux formats PDF/LaTeX et au compilateur collectif Wiki lorsque leur fidélité sera démontrée.
5. Relier les étapes d'approbation au Manager (C1/C2/C3), et conserver GitHub Wiki comme opération distincte. Le rendu privé n'est jamais un consentement à publier.

**Aucune assertion n'est créée, aucune autorisation n'est attribuée et aucun push GitHub n'est effectué par ce moteur.**

## Commands

```bash
python -m spek check
python -m spek build --out dist --formats html,pdf,tex
python -m spek verify-site dist
```

The build generates a landing page, a per-language article page, TeX sources, and PDFs (if selected). Output is staged locally and replaced as an integral directory rather than silently mixed with older builds.

## Recursive CLI — current parser reference

The following flags are declared by `spek/cli.py`; the common optional `--library-root` resolves the template library. These commands are separate from the historical `check`/`build` engine.

| Command | Required | Optional / defaults |
| --- | --- | --- |
| `compose-check` | `--instance` | `--library-root` |
| `compose-dialogue` | `--instance`, `--out` | `--library-root`, `--language` (default fr), `--requests-dir` |
| `compose-preview` | `--instance`, `--realizations`, `--out` | `--library-root`, `--language` (default fr), `--title` (default Composition — aperçu privé) |
| `compose-import-semantik` | `--instance`, `--requests-dir`, `--results-dir`, `--out` | `--library-root`, `--language` (default fr) |
| `discourse-audit` | `--instance` | `--library-root`, `--format` (default text) |
| `compose-source-check` | `--instance`, `--state-source` | `--library-root`, `--identity-map` |
| `compose-lock` | `--instance`, `--requests-dir`, `--out` | `--library-root`, `--language` (default fr), `--source-graph`, `--identity-map` |
| `compose-verify-lock` | `--lock`, `--instance`, `--requests-dir` | `--library-root`, `--source-graph`, `--identity-map` |
| `rhetoric-list` | — | `--family`, `--format` (default text) |

`compose-source-check` checks existence against a supplied graph; it does not establish truth. `compose-lock` and `compose-verify-lock` bind and verify a private handoff, not release authority. Do not use `compose-preview` before validating actual request/result pairs when producing a non-fixture candidate.

## Manifest

`dist/manifest.json` records:

- Build mode: `demonstration` or `production_candidate`.
- Article ID and ordered languages.
- Layout IDs and versions.
- Hashes of the input article, realization bundle, and layout definitions.
- SHA-256 checksums for every emitted file except the manifest itself.
- A status explicitly stating that the material is **built, not published or activated**.

Run `verify-site` before distributing a site. It refuses unknown extra files, altered checksums, symlinks and unsafe manifest paths.

## Rendering limitations

PDF uses ReportLab; `.tex` is generated separately and can be typeset using XeLaTeX. Cross-format visual parity is reviewed manually; a matching checksum is not an assertion that the scientific text is correct.

## Reproducibility

Given unchanged inputs, renderers should produce repeatable files. Keep versions of the compiler, environment, font availability, and upstream realization bundles when preserving research releases.

## Private Wiki drafts (integrated Spek Wiki extension)

When using the integrated Spek Wiki code, `python -m spek build-wiki` emits Markdown plus a distinct draft `manifest.json`; `python -m spek verify-wiki <output>` checks its inventory. This verifies local file consistency, **not** SemantiK/GF attestations, signed C1/C2/C3 approvals, Wiki activation or public deployment. See [[Wiki Draft Workflow]].


**Historical registry check:** `python -m spek check-wiki-compositions` validates the 19 reusable recipes. For current explicit private registry-first production, use the registered orchestration entry point `scripts/orchestrer_registre_spek.py` with the owner procedure in `docs/POINT_ENTREE_REGISTRES_SPEK.md`. It checks plan, instances, source and digests, without adopting an assignment. It does **not** validate the 127 preliminary plans against live canonical data or approve any publication. See [[Template Library and AI Compositions]].
