# TODO

## Current Phase

The repository has been initialized as a `paper-cli` literature-library repository. Documentation now defines the expected agent workflow, classification taxonomy, quality gates, and publication rules. No papers have been imported yet.

## Immediate Tasks

- [x] Initialize the library with `paper init`.
- [x] Add `AGENTS.md` for agent operating rules.
- [x] Add public `README.md`.
- [x] Add `TODO.md` as the continuation ledger.
- [x] Document classification taxonomy.
- [x] Document agent workflow and quality gates.
- [x] Document `paper-cli` bundle contracts relevant to this library.
- [x] Add a reusable paper-note template.
- [x] Create the GitHub repository and push the initial public version.
- [ ] Import the first seed PDF corpus.
- [ ] Run `paper convert --pending --dry-run --json`.
- [ ] Convert the seed corpus with MinerU.
- [ ] Run `paper doctor --strict --json` after conversion.
- [ ] Add Chinese notes for the first high-priority papers.
- [ ] Decide which PDFs and generated artifacts are safe to publish.

## Library Growth Plan

- [ ] Seed `physics/laser-plasma` with laser wakefield acceleration and micro-plasma waveguide papers.
- [ ] Seed `physics/strong-field-qed` with strong-field QED and nonlinear Compton/Breit-Wheeler papers.
- [ ] Seed `physics/hedp` with high-energy-density physics review and experiment papers.
- [ ] Seed `physics/pic` with PIC method, code, and benchmark papers.
- [ ] Seed `ai-for-science/ml-for-plasma` with ML-assisted plasma modeling papers.
- [ ] Create collection-level README files after each collection has at least five curated papers.
- [ ] Add citation exports if `paper-cli` later exposes BibTeX/CSL workflows.

## Quality Gates

- [ ] Before each publishable update, run:

  ```bash
  uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache status --json
  uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache doctor --json
  uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache doctor --strict --json
  ```

- [ ] For each imported batch, record:
  - source folder or source list;
  - collection target;
  - import count;
  - duplicate count if reported;
  - conversion count;
  - failed or pending bundles;
  - publication/licensing decision.

## Development Record

### 2026-05-31

- Initialized `/Volumes/PHILIPS/programs/paper-cli-cache` with:

  ```bash
  uv run paper init /Volumes/PHILIPS/programs/paper-cli-cache --json
  ```

- Generated base library files:
  - `paper-cli.yaml`
  - `collections/`
  - `inbox/`
  - `indexes/papers.jsonl`
  - `indexes/jobs.jsonl`

- Added documentation so future agents can manage this repository according to the `paper-cli` bundle format rather than ad hoc file conventions.
- Created public GitHub repository: <https://github.com/lin-qian123/paper-cli-cache>
- Added a CC BY 4.0 license note for original repository docs/notes/metadata, with third-party paper material explicitly excluded unless separately licensed.

## Blockers And Watchpoints

- GitHub publishing requires a configured authenticated GitHub account through `gh` or another available Git remote.
- Public publishing of PDFs requires license review. Do not commit restricted PDFs by default.
- AI repair and extraction require `PAPER_AI_*` provider configuration; keep secrets outside git.
- MinerU conversion requires a valid local MinerU executable or `MINERU_API_KEY`, depending on selected backend.
