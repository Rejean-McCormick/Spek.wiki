# Troubleshooting

**`Missing realization <key>/<lang>`** — Every used phrase key must have an entry for every requested language. Add reviewed text; do not invent a fallback.

**`Wrong kind <kind>`** — A section slot references a semantic unit of the wrong type. Consult the JSON layout's `allowed_kinds`.

**`Cardinality violation`** — A slot contains fewer than its required minimum or more than its allowed maximum.

**`Result ... evidence not linked to claim`** — Add a legitimate claim-to-evidence relation in the source projection, or remove the unsupported evidence card.

**`Publishing refuses fixtures or unqualified realizations`** — Real publishing is blocked for illustrative content. Do not change status flags just to bypass the gate; obtain actual qualified inputs and approvals.

**`Missing source state reference check`** — A production candidate requires a matching supplied state snapshot and origin reference. This check alone does not authenticate a JCS commitment.

**`File altered since compilation`** — An output changed after manifest generation. Rebuild from verified sources; do not edit generated files by hand.

**`No module named reportlab`** — Install `requirements.txt`, or build only `--formats html,tex`.

**Wiki clone fails** — Enable Wiki and create its first `Home` page on GitHub. Check the owner/repository spelling and your authentication.

**No remote GitHub repository** — The local archive is Git-ready, but GitHub account creation is an explicit external action. Follow project `docs/GITHUB_SETUP.md`.


**The Spek `.pyw` opens but I do not know what to do** — Start with [[Spek Studio User Guide]]. Use **Open a Kristal…** for a read-only structural proposal, or **Open an article…** with `realizations.json` for a real HTML preview.

**Open a Kristal does not enable Verify / HTML Preview** — Expected behavior. These actions require explicit `article.json` and `realizations.json`, which cannot be guessed from the raw Kristal.

**The registry lists 127, but approved assignments are empty** — The 127 are **AI proposals**; `kristal-assignments.json` is intentionally empty until source pins, selected assertions and reviews are approved. See [[127 Kristal Composition Registry]].

**A proposal references a layout that is not available** — The 19 specialized types are design specifications, not installed renderers. Do not substitute an unrelated layout or fabricate required slots.

**My local Kristal differs from the source review** — The source review's raw SHA-256 pins an uploaded snapshot, not the current live canonical commitment. Reinspect the new state and obtain the necessary editorial authorization before updating an approved assignment.
