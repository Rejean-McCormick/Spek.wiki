# Epistemic and Security Boundaries

## Branch 04 private editorial boundary

> Source: `docs/BRANCH04_EDITORIAL_RUNTIME_ALIGNMENT.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

**Scope:** `TARGET_DESIGN` plus named local tests; not a public release, current Git HEAD or production assertion.

Spek 0.5.0 is an autonomous multilingual editorial product. It accepts typed units and approved short realizations and may call SemantiK's public CLI with an explicit request mapping, but it neither certifies GF/PGF runtimes nor approves facts or publishes automatically. `spek.slot-dialogue/1.0` is a **private plan** of allowed language forms; missing obligations and unsupported grammar fail closed.

**Implemented safety correction:** `spek/semantik_execution.py::realize_mapping` now deletes its temporary private staging directory on **any failed** realization or transfer. This prevents residual typed semantic requests/results after a failed render. Successful output still returns `private_work_dir` for explicit local review; callers must clean it when finished. `tests/test_semantik_execution.py` covers both behaviors. This change does not add a publication gate or a new SemantiK API.

**Owner handoff:** the current SA request schema exposes communicative force and supported block kinds, not arbitrary long-form rhetorical generation. A dedicated v11-derived-view→SemantiK ACL is **TBD** and cannot be invented here. An editor may publish a Spek artifact only under a separately authorized target and license/privacy review.

## Distinctions that must remain separate

| Operation | Responsibility |
| --- | --- |
| Canonical state authoring | Kristal upstream authority, not Spek |
| Evidence and claim qualification | Scientific/Framework governance |
| Per-language sentence realization | SemantiK or reviewed supplier |
| Arketype profile selection | Upstream editorial / structure owner |
| GitHub Wiki Markdown composition | Spek optional Wiki renderer |
| Layout composition | Spek's typed slot compiler |
| Public disclosure consent | Authorized owner/release process |
| Pages deployment | Explicitly protected GitHub workflow |
| Kristal activation | Separate upstream activation controller |

## What the validator does

Spek checks mandatory slots, allowed unit kinds, evidence links, language availability, input status declarations, HTML/LaTeX escaping, build hashes and path integrity. Production preflight can check that a supplied state reference matches metadata in a supplied snapshot.

## What it does not do

No verification of JCS commitment from canonical source bytes, no scientific peer review, no detection of misinformation, no grammatical certification, no translation equivalence proof, no cryptographic signature authentication, no permission to disclose, and no C1/C2/C3/C4 release authorization. The demonstration article is fictional.

## Security hygiene

Never place raw private state dumps, credentials, unapproved research material, or PII in `published-site/`, reports, or public wiki pages. Protect the `public-pages` environment with required reviewers and minimal workflow permissions.

## Specific Wiki cautions

- An Arketype label or a successful Spek template verification never authorizes a claim or creates evidence.
- A SemantiK `qualified` field in `realizations.json` is not a cryptographic RuntimeSet attestation.
- Markdown Wiki drafts may contain identifying or confidential rendered text even if internal source IDs and locators are omitted. Human disclosure review remains necessary.
- The `kristal-public` collection, Spek's own software wiki, and the `kristal-public.wiki.git` publishing repository are **different locations**. Never push a private draft to any of them without separate review and approval.
