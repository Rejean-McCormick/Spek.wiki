# FAQ

### Is Spek a new language model?

No. It composes *existing short expressions* into a structure with defined argumentative roles. SemantiK can be one realization provider.

### Does Spek write scientific paragraphs?

Not yet. Its central proposition is that a reader can understand many scientific ideas faster through reproducible result cards, argument maps and comparisons rather than invented transitions in free-form prose.

### Can I reuse a layout across research projects?

Yes. Slot contracts and dedicated renderers can be reused with different semantic IDs and expression bundles.

### Can I publish in other languages?

The current prototype explicitly supports English, French, and Italian. More languages require realization inputs, localized labels, tests and review; they are not automatically supported by SemantiK's experiments.

### Does `--production` make the research certified?

No. It checks declarations and pinned metadata. Authentic upstream scientific, translation and disclosure approvals remain separate.

### Is GitHub needed to compile?

No. Builds are local and offline. GitHub is an optional distribution/verification channel for vetted derived output.

### Is the wiki part of the same repository?

Wiki **source files** live in `wiki/`. The published GitHub Wiki is a second Git repository that must be initialized and synced explicitly.

### Why no license file?

The intellectual-property owner has not selected a distribution license. No open-source grant is assumed; see `LICENSE-DECISION.md`.

### Does Spek write the prose for a Kristal Wiki?

No. **SemantiK Architect** produces bounded expressions from an explicit semantic communication request; **Spek** arranges already supplied realizations into typed layouts prescribed by an **AI-authored composition** and checked for compatibility with **Arketype**. The content-selection step is owned upstream by the Kristal publication process. See [[Kristal Wiki Architecture]].

### Can I run `build-wiki` on a clean Spek 0.5 checkout?

No. A historical clean Spek 0.5 checkout does not include the optional Wiki commands. The integrated Spek package discussed here includes `build-wiki`, `verify-wiki`, and `list-wiki-templates`.

### Does a successful Wiki draft mean the GitHub Wiki is online?

No. Draft compilation and SHA-256 verification are local checks. Signed publication approvals, GitHub Wiki activation, and a separate authorized push are still required.


### Has the AI assigned the best templates for all 127 Kristals?

Not as approved assignments. The AI authored **127 preliminary proposals** from the Manager inventory; **five** were subsequently reviewed against portable v8 sources. The other **122** require source-based analysis. `kristal-assignments.json` remains empty. See [[127 Kristal Composition Registry]].

### Why can I open a Kristal but not preview its full Wiki?

**Open a Kristal** displays declared metadata and an explicit proposal or review, in read-only mode. It does **not** run SemantiK, select assertions or build an article. **Open an article** with a matching `realizations.json` to enable verification and actual HTML preview. See [[Spek Studio User Guide]].

### Are the 19 specialized templates implemented?

No. They are structural **design specifications only**, not compiled Spek layouts. Only the eight layouts in `layouts/` are executable. See [[Five Structural Reviews]].
