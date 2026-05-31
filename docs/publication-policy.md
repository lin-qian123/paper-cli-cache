# Publication Policy

This repository is intended for public GitHub release, but the literature corpus may include files with different redistribution rights.

## Safe To Commit

- Project documentation.
- `paper-cli` library configuration.
- Collection README files.
- Manually written notes.
- Metadata records when they do not expose private data.
- Generated summaries or source maps only when derived-artifact publication is allowed by the paper license and source policy.

## Review Before Commit

- `original.pdf`
- `paper.md`
- `images/`
- `raw/mineru/`
- AI-generated extracts derived from restricted full text.

## Never Commit

- API keys.
- `.env` files containing secrets.
- Private provider configuration.
- Unpublished or confidential papers.
- PDFs without clear redistribution permission.

## Practical Default

For the first public version, publish the repository scaffold and documentation. Add papers later in controlled batches after license review.

If restricted papers must be managed locally, keep them out of git and publish only allowed metadata or notes.

