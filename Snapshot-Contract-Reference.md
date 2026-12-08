# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Structural and interop descriptors; no guarantee of semantic faithfulness or publication rights.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Article-Source-Format) · [Home](Home)

## `template_library/wiki/kristal-assignment.schema.json`

SHA-256: `594b0c7ebb86c152433464de7ef12afd26a89c0691ce9f6a7711efcfeb999b94`

- `title`: `"AI reviewed per-Kristal Wiki composition assignment"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `kristal_identity` | yes | type="string"; minLength=1 |
| `source_state_ref` | yes | type="string"; minLength=1 |
| `state_sha256` | yes | type="string"; pattern="^[a-f0-9]{64}$" |
| `primary_archetype` | no | type="string" |
| `archetype_confirmation` | no | type="string"; enum=["observed","provisional","verified"] |
| `composition_id` | yes | type="string"; pattern="^arketype-[a-z0-9-]+$" |
| `supplementary_composition_ids` | no | type="array"; uniqueItems=true; items: type="string" |
| `section_bindings` | yes | type="array"; minItems=1; items: type="object" |
| `editorial_review` | yes | type="string"; enum=["pending","approved"] |
| `publication_authorization` | no | type="string" |
| `design_notes` | no | type="string" |

## `interop/dik-federation-interface-0.1.schema.json`

SHA-256: `98243d0abe9605c6924825dabeb1992d10ffe735d3b239ff7b2e4e928d2a745b`

- `title`: `"diK derived federated semantic registry manifest — candidate"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `profile` | yes | const="dik.federated-semantic-registry/0.1-candidate" |
| `purpose` | yes | const="read_only_derived_index_not_canonical" |
| `status` | yes | const="CANDIDATE_FEDERATED_VIEW" |
| `sqlite_file` | yes | const="registry.sqlite3" |
| `sqlite_sha256` | yes | type="string"; pattern="^[a-f0-9]{64}$" |
| `languages_target` | yes | const=["en","fr","es","de","nl","sv","da","nn","fi","et","af","it","pt"] |
| `automatic_approvals` | yes | const=0 |
| `published_dictionaries` | yes | const=0 |
| `new_semantic_authority_created` | yes | const=false |
| `statistics` | yes | type="object" |

## `integrations/konstellation_light/contract.schema.json`

SHA-256: `5858ed0eff17ce6bfb9b4e2f79da9a9f00052fa1226ac38c414c0758ba5abe29`

- `title`: `"Konstellation optional, derived multilingual reader sidecar"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="konstellation.multilingual-read/1.0" |
| `slug` | yes | type="string"; pattern="^[a-z0-9][a-z0-9-]{0,99}$" |
| `state_ref` | yes | type="string"; minLength=1; maxLength=300 |
| `surface_digest` | yes | type="string"; pattern="^sha256:[0-9a-f]{64}$" |
| `locale` | yes | type="string"; pattern="^[A-Za-z]{2,8}(-[A-Za-z0-9]{1,8})*$" |
| `authority` | yes | const="derived_non_authoritative" |
| `entries` | yes | type="array"; maxItems=12000; items: $ref="#/$defs/entry" |
| `relations` | no | type="array"; maxItems=5000; items: $ref="#/$defs/relation" |

Named definitions: `text`, `entry`, `provenance`, `relation`.
