# Template Library and AI Compositions

> **December 7 snapshot:** start with [[Registry-First-Orchestration]] for the current private registry-to-page path, [[Recursive-Discourse-Contracts]] for recursive templates and [[Agriculture-Multilingual-Pilot]] for pilot limitations. Existing examples and qualification claims retain their original scope.

Spek keeps template families in **one library**. Shared executable layouts are separate from family-specific editorial metadata.

```text
Spek/
├── template_library/
│   ├── wiki/
│   │   ├── archetype-profiles.json
│   │   ├── composition-registry.json
│   │   ├── compositions/                      # 19 reusable AI editorial recipes
│   │   ├── kristal-ai-proposals.json          # 127 preliminary individual plans
│   │   ├── kristal-structure-reviews.json      # 5 inspected source snapshots
│   │   ├── specialized-template-designs.json  # 19 designs not yet renderable
│   │   ├── kristal-assignments.json            # empty: no approved assignments
│   │   └── CATALOGUE_REVUE_STRUCTURELLE_127.html
│   ├── educational/                           # reserved category
│   ├── scientific/                            # reserved category
│   ├── report/                                # reserved category
│   └── book/                                  # reserved category
├── layouts/                                   # eight executable shared contracts
└── Spek_Template_Manager.pyw
```

The legacy root-level `wiki-templates/` folder is **not** the active library in this version. The current recursive registry also contains `template_library/rhetorical/templates/*.json` (62 models). The single entry point `scripts/orchestrer_registre_spek.py` verifies explicit source, plan and instance binding. Do not overwrite personal files when removing an old copy.

## Three levels — do not confuse them

1. **Arketype profile:** compatible layout set for a structural archetype, not a per-Kristal choice.
2. **AI composition recipe:** an authored ordered arrangement of templates; 19 reusable recipes exist.
3. **Per-Kristal proposal:** a specific AI-authored document plan, with reasons, gaps and review status; 127 preliminary proposals exist.

The distinct **approved assignment** contract would bind an exact Kristal identity and pinned state to selected sections and real assertion references. **None have been approved.**

### Status of specialized layouts and recursive templates

The historical article engine renders eight base contracts. The November registry entry point lists 27 combined layout/design entries and 62 recursive rhetorical templates; the latter have implemented discourse models for private HTML/Markdown previews. These two registries are not interchangeable. The 19 additional designs in `specialized-template-designs.json` are **specifications only**. They include relational networks, taxonomic trees, ledgers, trajectories, state matrices and other structures unsuitable for a generic card. Having a proposed design in the library **does not make it executable**.

## Quick commands

```powershell
cd C:\mycode\Spek_Semantic-publishing\Spek
py -3 -m spek list-template-categories
py -3 -m spek list-wiki-templates
py -3 -m spek list-wiki-compositions
py -3 -m spek check-wiki-compositions
```

The graphical registry and static HTML catalog can be consulted even though the final approved-composition-driven end-to-end Kristal Wiki projection is not yet complete.

Read [[127 Kristal Composition Registry]], [[Five Structural Reviews]], [[Spek Studio User Guide]], and [[Layout Catalog]].
