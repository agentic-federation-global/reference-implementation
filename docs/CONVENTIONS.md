# Documentation and versioning

Write Markdown in UTF-8. Use ISO 8601 dates, descriptive links, relative paths within a repository, and plain English as the shared working language. Record scope, owners by role, status, updated date, rationale, and open questions on substantive documents. Keep meeting records and decisions searchable in the appropriate visibility boundary.

- Specifications use an identifier such as `AFG-PROTO-0001` and revision `draft-01`. Increment the draft revision when circulating a new snapshot. Use states Draft, In Review, Approved for Publication, Published, Superseded, and Withdrawn. Link the approval record and archive superseded revisions.
- Architecture decisions use `docs/adr/0001-descriptive-title.md` with context, decision, alternatives, consequences, status, and date.
- Approved software releases use SemVer tags `vMAJOR.MINOR.PATCH` and a changelog. During initial development, use `0.y.z` and document compatibility changes. Record protocol revision and adapter versions separately.
- Use feature branches and pull requests into `main`. Release notes identify the scope, migration steps, compatibility limits, and validation evidence.
