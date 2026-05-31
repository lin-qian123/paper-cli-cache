# Curation Policy

This library should grow through auditable, repeatable operations.

## Metadata Priority

Prefer metadata in this order:

1. Publisher or DOI metadata.
2. arXiv or formal preprint metadata.
3. MinerU-extracted title and author information.
4. PDF embedded metadata.
5. Filename inference.
6. Manual curator correction.

When manual corrections are made, record the reason in bundle notes.

## Deduplication

Use these keys:

1. PDF SHA-256 through `paper-cli` stable IDs.
2. DOI.
3. arXiv ID.
4. Normalized title plus first author plus year.

Do not create a second bundle for the same paper unless there is a clear edition or version reason. If versions matter, document them in notes.

## Notes

Use `templates/paper-note.md` for human notes. Place notes under:

```text
<paper-bundle>/notes/
```

Keep notes separate from generated files. Do not rewrite `paper.md` to add commentary.

## AI Use

AI repair and extraction are allowed when provider configuration is available, but the output must remain provenance-aware:

- `paper repair` may repair metadata and low-risk Markdown defects according to `paper-cli` policy.
- `paper extract summary` may write `extracts/summary/` outputs.
- Scientific interpretation, critique, and Chinese reading notes should be stored in `notes/`.
- Do not use AI to silently rewrite formulas, tables, references, or scientific claims.

## Batch Record

For each batch, update `TODO.md` with:

- source path or source list;
- target collection;
- import count;
- duplicate count if available;
- conversion backend;
- converted, failed, and pending counts;
- doctor result;
- publication/licensing decision;
- next action.

