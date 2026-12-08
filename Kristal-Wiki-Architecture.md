# Kristal Wiki Architecture

## Private composition and publication boundary

> Source: `docs/BRANCH04_EDITORIAL_RUNTIME_ALIGNMENT.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

**Scope:** `TARGET_DESIGN` plus named local tests; not a public release, current Git HEAD or production assertion.

Spek 0.5.0 is an autonomous multilingual editorial product. It accepts typed units and approved short realizations and may call SemantiK's public CLI with an explicit request mapping, but it neither certifies GF/PGF runtimes nor approves facts or publishes automatically. `spek.slot-dialogue/1.0` is a **private plan** of allowed language forms; missing obligations and unsupported grammar fail closed.

**Implemented safety correction:** `spek/semantik_execution.py::realize_mapping` now deletes its temporary private staging directory on **any failed** realization or transfer. This prevents residual typed semantic requests/results after a failed render. Successful output still returns `private_work_dir` for explicit local review; callers must clean it when finished. `tests/test_semantik_execution.py` covers both behaviors. This change does not add a publication gate or a new SemantiK API.

**Owner handoff:** the current SA request schema exposes communicative force and supported block kinds, not arbitrary long-form rhetorical generation. A dedicated v11-derived-view→SemantiK ACL is **TBD** and cannot be invented here. An editor may publish a Spek artifact only under a separately authorized target and license/privacy review.

## Principle: content authority, articulation, composition and publication stay separate

A Kristal Wiki page is a **read-only, derived communication projection** of an approved set of Kristal assertions. It is not the canonical Kristal state, and an attractive template is never a license to publish or to alter the meaning.

```text
Canonical Kristals in locals/ (private; semantic authority)
      |
      v
Kristal-Manager / Framework (selection, provenance, eligibility, C3)
      |
      | explicit selected assertions and communication obligations
      v
SemantiK Architect (semantic -> short, bounded, traceable realizations)
      |
      | CommunicationResult / realization_key / runtime identity
      v
Spek (typed article + Arketype-compatible layout -> Wiki Markdown)
      |
      | PRIVATE markdown draft + SHA-256 manifest
      v
Separate scientific, linguistic, disclosure and C1/C2/C3 approval
      |
      v
kristal-public collection and GitHub Wiki (explicit, authorized push)
```

## Who owns what?

| Component | Responsibility | What it must not do |
| --- | --- | --- |
| Kristal and `locals/` | Canonical meaning, assertions, identifiers, provenance | Delegate semantic truth to formatting |
| Kristal-Manager | Explicit selection, intake, readiness, publication orchestration | Assume a layout or text generator grants C1/C2 permission |
| Kristal Framework / validators | Contracts and qualifying integrity checks | Infer absent evidence |
| Arketype | Structural vocabulary and compatibility profiles for AI-authored editorial plans | Choose claims or forge missing mandatory slots |
| SemantiK Architect | Plan and realize **provided** communication obligations, traceably | Choose facts, write unrestricted articles, improvise fallback prose |
| Spek | Bind typed semantic units, frozen realization keys and layout slots | Invent sentences, claim authority or verify external signatures |
| `kristal-public` | Public, versioned *eligible derived* collection | Become a second canonical source |
| GitHub Wiki | Human-readable Markdown navigation and presentation | Substitute for a release gate |

## Versioned hand-offs

1. A trusted producer supplies `semantik.kristal-v6.communication-projection/1.0`, containing a portable Kristal v6-compatible state reference, selected assertions and a mapped `communication_request`. The SemantiK `KristalV6Acl` checks selected-assertion `source_refs` and maps to `CommunicationRequest`.
2. A released SemantiK RuntimeSet attempts realization in the selected language. `CommunicationResult` carries blocks, coverage, deterministic result identity, runtime/profile and source references. Failure is reported, **not** hidden with a template-generated sentence.
3. An upstream adapter binds approved results to the exact keys used by `kristal.layout-article-source/0.1` and `kristal.layout-realizations/0.1` (`channel: semantik_architect`).
4. The AI-authored composition register identifies ordered, compatible sections. The `spek.wiki-archetype-templates/1.0` profiles constrain allowable section layouts for the selected Arketype. Spek validates slots and emits private `spek.wiki-draft/1.0` Markdown.
5. The collection stage can aggregate by C3 index and pin a Git revision; publication still requires independently checked authorization and a separate push.

**Compatibility note:** a v9 state snapshot is not directly the SemantiK v6 communication request. An upstream, provenance-preserving projection is required; merely changing a version string is not valid integration.

## Current implementation boundary — 2 November 2026

- **Rendering:** eight executable typed layouts and private Wiki Markdown draft support in the integrated Spek package.
- **Editorial designs:** 19 candidate recipes and 127 AI-authored individual plans, with five deeper structural reviews.
- **Not renderable yet:** 19 specialized layout designs, such as networks, ledgers and trajectories.
- **Not approved:** `kristal-assignments.json` contains no verified, state-pinned assignments.
- **Still missing:** reviewed assertion-to-request-to-realization-to-article mapping for actual publication, qualified SemantiK RuntimeSet coverage, independent authorization/attestation verification and live Wiki deployment.

See [[Wiki Templates by Archetype]], [[Wiki Draft Workflow]], [[SemantiK Integration]] and [[Epistemic and Security Boundaries]].


**Authority clarification:** AI produces the structural composition **outside Spek**. Spek reads the explicit register, validates supplied typed sections and compiles; it does **not** infer templates by scanning Kristal folders. See [[127 Kristal Composition Registry]] and [[Spek Studio User Guide]].
