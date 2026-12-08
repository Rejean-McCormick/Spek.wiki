# Educational Privacy

Spek is a static publisher, not an authenticated student portal. It **must not** embed learner identities, individualized assessments, teacher-only solutions, student media, session grants, private diagnoses, consent metadata or hidden classroom access controls in public HTML/JSON/PDF.

The `spek.educational-projection/1` import accepts curated `public_demo` or already reviewed `public_released_excerpt` only, for **local preview**. Structural allowlist checks reject unrecognized fields and sensitive file locators; no technical filter can certify the privacy of arbitrary natural-language prose. Review the entire exported data with the school/institution. Kompose authorization, Ekole pedagogy and source/publication rights remain independent decisions.

See [[Ekole Integration]] and [[Kompose Integration]].

## Owner privacy contract

> Source: `docs/EDUCATIONAL_PRIVACY.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

Spek's HTML and `document.json` are downloadable static artifacts. **A browser-only role filter is never an access boundary.** Do not export school records, teacher solutions, learner identifiers, private diagnoses, classroom-only rights, per-student progress, consent records, photographs or multimedia links requiring authorization. Do not rely on a hidden panel, CSS blur, `robots.txt`, or a school UI to secure static content.

`import-educational` uses a strict whitelist and refuses unknown nested fields, unfamiliar classifications, incomplete exports, evidence from teacher/private locations, unreferenced realization entries, and nonpublic Kompose sessions. It also records the input projection SHA-256. **This is structural validation, not a privacy audit or verification of true export authority.** An operator must review all text, source references and linked media before even a private demo is shared. The importer never grants scientific, curriculum, language or publication approval; the original Kristal state is unchanged.

Use test data before approved exports. GDPR/Quebec education privacy, parental/guardian consent and the institution's retention and revocation processes require their own review. Static deployments cannot provide immediate revocation of downloaded copies. The Spek GitHub Pages workflow continues to reject demonstration builds.
