# Architecture

React and Tiptap present an editable document as a sequence of blocks. Express manages authentication, document APIs, analysis, rewriting, practice feedback, citations and export. PostgreSQL stores documents, blocks, versions and subscriptions. The Python NLP service provides linguistic preprocessing; external AI results are applied only after identity/revision checks.

The key interaction loop is review → practice → inspect → apply. Saved versions give the writer a recovery path. Citation transformations and export operate on structured content instead of replacing the entire document with an opaque response.

Asynchronous results carry document/block identity, revision/hash and pipeline generation information. A result from an older edit must not silently overwrite a newer block. Realtime messages provide updates while server-side state remains authoritative.

The owl reflects request state and feedback. It is a part of the interaction design, not evidence that a network operation succeeded. The interface must preserve actionable error and recovery paths when external services fail.
