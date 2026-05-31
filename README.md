# paper-cli-cache

Open literature-library repository managed by `paper-cli`.

GitHub: <https://github.com/lin-qian123/paper-cli-cache>

This repository is the paper-library companion to the local `paper-cli` project at `/Users/yuxiangzhang/Documents/program/paper-cli`. It is organized as an agent-readable research corpus: PDFs are imported as self-contained bundles, converted with MinerU, indexed by stable metadata, and then enriched with notes and structured extraction artifacts.

## Project Positioning

`paper-cli-cache` is a curated, scalable literature library for high-energy-density physics, laser-plasma physics, strong-field QED, PIC simulation, radiation sources, diagnostics, and AI-for-science methods in those areas.

The repository is designed for agents and humans to work on the same corpus without guessing file layout. The durable interface is the `paper-cli` bundle contract:

- `paper.yaml` for canonical paper metadata and state.
- `original.pdf` for the copied source PDF when redistribution is allowed.
- `paper.md` and `images/` for MinerU-converted reading surfaces.
- `conversion.json` for conversion state.
- `repair.json` for conservative AI repair results.
- `extracts/summary/` for structured article summaries and source maps.
- `indexes/papers.jsonl` and `indexes/jobs.jsonl` for rebuildable library indexes.

## Current Status

- Repository initialized as a `paper-cli` library on 2026-05-31.
- Root operating documents are in place: `AGENTS.md`, `README.md`, and `TODO.md`.
- `paper-cli.yaml`, `collections/`, `inbox/`, and `indexes/` were generated with `paper init`.
- Classification, agent workflow, quality-gate, and publication policies are documented under `docs/`.
- No papers have been imported yet.

## Quick Start

Run commands from the `paper-cli` source checkout:

```bash
cd /Users/yuxiangzhang/Documents/program/paper-cli
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache status --json
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache doctor --json
```

Import PDFs into a known collection:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache import /path/to/pdfs --collection physics/laser-plasma --json
```

Import uncertain papers into the inbox:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache import /path/to/pdfs --inbox --json
```

Plan conversion before writing files:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache convert --pending --converter mineru-local --dry-run --json
```

Convert pending papers with local MinerU:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache convert --pending --converter mineru-local --json
```

Inspect one paper:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache inspect <paper-id-or-query> --json
```

Extract structured summaries:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache extract summary --paper <paper-id-or-query> --json
```

## Directory Structure

```text
paper-cli-cache/
  AGENTS.md
  README.md
  TODO.md
  paper-cli.yaml
  collections/
    <topic>/<subtopic>/<paper-bundle>/
  inbox/
    <paper-bundle>/
  indexes/
    papers.jsonl
    jobs.jsonl
  docs/
    agent-workflow.md
    classification-taxonomy.md
    curation-policy.md
    paper-cli-contract.md
    publication-policy.md
  templates/
    paper-note.md
```

## Classification Taxonomy

Initial top-level taxonomy:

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

See `docs/classification-taxonomy.md` for naming rules and examples.

## Agent Operating Model

Agents should use `paper-cli` commands rather than custom scripts whenever possible. The expected loop is:

1. Check status and doctor output.
2. Import PDFs into a collection or inbox.
3. Convert with MinerU after a dry run.
4. Inspect metadata and artifacts.
5. Repair or extract summaries only when provider configuration is available.
6. Run strict doctor checks.
7. Update `TODO.md` with progress, blockers, and next actions.

Detailed instructions are in `AGENTS.md` and `docs/agent-workflow.md`.

## Publication Notes

This repository is intended to become a public GitHub repository, but copyright boundaries matter:

- Only commit PDFs that are clearly redistributable.
- For restricted PDFs, commit metadata, notes, and allowed derived artifacts only.
- Do not commit provider secrets or private `.env` files.
- Keep large generated files under review before adding them to git.

See `docs/publication-policy.md`.

## License

Original repository documentation, notes, templates, and curation metadata are released under CC BY 4.0 unless a file says otherwise. Third-party papers, PDFs, figures, and publisher-derived artifacts remain under their original licenses and must be reviewed before publication.

## Completed Progress

- 2026-05-31: Initialized the library with `paper init`.
- 2026-05-31: Added project-level agent instructions and public README.
- 2026-05-31: Added taxonomy, workflow, curation, contract, publication, and note-template documentation.
- 2026-05-31: Created and pushed the public GitHub repository.

## Next Steps

1. Create the GitHub repository and push this initialized library.
2. Import the first seed corpus into `inbox/` or a stable collection.
3. Run MinerU conversion and strict doctor checks.
4. Add first-pass Chinese notes for high-value papers.
5. Decide which generated artifacts and PDFs are safe to publish openly.
