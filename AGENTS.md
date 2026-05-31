# AGENTS.md

## Project Goal

Build and maintain this repository as an open, scalable paper library managed by `paper-cli`.

This repository is the literature-library companion to `/Users/yuxiangzhang/Documents/program/paper-cli`. It is not the `paper-cli` source repository. Agents should use the `paper-cli` command surface and file contracts to import, classify, convert, inspect, summarize, and audit papers as structured bundles.

## Repository Contract

- Treat this directory as the active paper library root.
- Use `/Users/yuxiangzhang/Documents/program/paper-cli` as the local development checkout for the `paper` CLI.
- Prefer running commands from the `paper-cli` source checkout with `uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache ...`.
- Keep generated paper bundles self-contained under `collections/` or `inbox/`.
- Keep `paper-cli.yaml`, `paper.yaml`, `conversion.json`, `repair.json`, `indexes/*.jsonl`, and `extracts/summary/*` aligned with the upstream `paper-cli` contracts.
- Do not hand-edit generated bundle metadata unless a task explicitly calls for manual curation and the edit is recorded in the bundle notes or repository TODO.
- Never modify source PDFs in place. `paper-cli` copies source PDFs into bundles as `original.pdf`.
- Do not commit API keys, provider secrets, private `.env` files, or unpublished sensitive PDFs.

## Core Files To Maintain

During project work, keep these files current:

- `AGENTS.md`: agent operating rules for this library.
- `README.md`: public project overview, current status, usage, structure, and progress.
- `TODO.md`: backlog, development record, blockers, and continuation notes.

## Library Organization

- `collections/`: curated classified papers. Collection paths should be stable, lowercase where practical, and use `/` for hierarchy.
- `inbox/`: temporary landing area for imported papers whose final classification is not ready.
- `indexes/`: rebuildable `paper-cli` indexes and job history.
- `docs/`: human and agent documentation for workflow, taxonomy, quality gates, and contracts.
- `templates/`: reusable note and metadata templates for future curation.

Preferred initial collection taxonomy:

- `physics/hedp`
- `physics/laser-plasma`
- `physics/strong-field-qed`
- `physics/pic`
- `physics/radiation-sources`
- `ai-for-science/ml-for-plasma`
- `ai-for-science/surrogate-models`
- `methods/diagnostics`
- `methods/simulation`
- `reviews`

Use `inbox/` first when classification is uncertain. Move papers into `collections/` only when title, year, creators, topic, and relevance have been checked.

## Agent Workflow

1. Check current state with:

   ```bash
   uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache status --json
   uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache doctor --json
   ```

2. Import local PDFs with an explicit collection or inbox target:

   ```bash
   uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache import /path/to/pdfs --collection physics/laser-plasma --json
   uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache import /path/to/pdfs --inbox --json
   ```

3. Convert pending bundles with a planned dry run first:

   ```bash
   uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache convert --pending --converter mineru-local --dry-run --json
   uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache convert --pending --converter mineru-local --json
   ```

4. Inspect and summarize converted bundles as needed:

   ```bash
   uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache list --json
   uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache inspect <paper-id-or-query> --json
   uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache extract summary --paper <paper-id-or-query> --json
   ```

5. Finish by running:

   ```bash
   uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache doctor --strict --json
   ```

Record meaningful changes, known failures, and continuation hints in `TODO.md`.

## Curation Rules

- Prefer formal publication metadata over filename guesses.
- Keep DOI, arXiv ID, journal, year, creators, and title when available.
- Deduplicate by PDF hash first, then DOI, then normalized title.
- Keep generated extraction artifacts separate from human notes.
- Put human curation notes under the bundle `notes/` directory.
- When using AI repair or extraction, preserve provenance and avoid unreviewed scientific rewrites.
- Treat formula-heavy, table-heavy, reference, and OCR-damaged blocks as review targets unless `paper-cli` has already classified them as safe to patch.

## GitHub Publishing Rules

- This is intended to be an open-source public literature-library repository.
- Do not publish copyrighted PDFs unless their license and redistribution rights are clear.
- If a bundle contains restricted PDFs, keep those files out of git and publish metadata, notes, and derived open artifacts only when allowed.
- Before pushing, check `git status --short`, `git diff --stat`, and `uv run paper ... doctor --json`.

