# Verification and roadmap

The independent local PostgreSQL/NLP services started successfully and migrations 001–013 applied. Google initially rejected an unregistered 5175 callback; moving Paper to the already registered `localhost:5173` reached the real Google sign-in page. No mock identity or bypass is used for portfolio recording.

Verified on 2026-09-24:

- Real Google OAuth and a Stripe sandbox subscription; signed checkout/subscription webhooks unlocked the document API. Cancel-at-period-end and resume both changed the application state. No live payment or mock identity was used.
- Imported a private working DOCX; exercised block analysis, genuine rewrite generation/application, undo/redo, practice feedback and APA conversion/citation checking. The practice attempt received corrective feedback and was not silently applied.
- Restored an earlier version while retaining history. Exported a 12,718-byte DOCX through the actual download button and checked its ZIP structure, document/styles parts and reference text.
- Trashed/restored only the demonstration document; a second authenticated tab updated in both directions without reloading.
- Recorded 50 real frames for a ten-second GIF. Waiting/viewing time is compressed, not an API latency claim. Public images omit the title-page identity and redact account/library/version previews.
- Original check/build and 130 AI/editor tests plus 35 unit tests passed. One export test path named by the original package does not exist; it is listed in `distribution-audit.json`, not counted as tested.

The integration suite currently passes 17 of 21 tests. Three failures assume a blank document already contains a block; the implementation intentionally creates an empty document. The fourth expects a repeated checkout to return 200 but receives 201. These require fixture/contract review; do not label this a complete green suite or remove the failing tests to conceal them.

The sanitized copy includes available tests that the original Git ignore rules omitted. A single DOCX-fixture test explicitly skips when its private source papers are absent. Those papers must never be added to the public repository to make a test pass. A synthetic replacement and the missing export unit test are follow-up work. The real browser export check above covers the demonstrated file, not every export format boundary.

Still to verify separately: citation suggestions that require a manual patch, conflicting unsaved edits across tabs, and the exported file's final typography in a word processor. Existing tests cover several stale-result/ownership paths, but the representative walkthrough is not exhaustive product acceptance.

The old hosted deployment is retired. Restoring it is a separate operational task. The source distribution does not contain private credentials or papers, and the original project history is not republished.
