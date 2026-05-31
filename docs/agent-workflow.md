# Agent Workflow

This document is the operational checklist for agents maintaining this library.

## Paths

- Library root: `/Volumes/PHILIPS/programs/paper-cli-cache`
- `paper-cli` source checkout: `/Users/yuxiangzhang/Documents/program/paper-cli`

Run `paper-cli` commands from the source checkout:

```bash
cd /Users/yuxiangzhang/Documents/program/paper-cli
```

Always pass the library explicitly:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache <command>
```

## State Check

Start every maintenance pass with:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache status --json
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache doctor --json
```

Use `doctor --strict` before declaring a batch complete:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache doctor --strict --json
```

## Import

Use a stable collection when the target topic is known:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache import /path/to/pdfs --collection physics/laser-plasma --json
```

Use inbox when classification is uncertain:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache import /path/to/pdfs --inbox --json
```

After import:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache list --json
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache status --json
```

## Conversion

Plan conversion first:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache convert --pending --converter mineru-local --dry-run --json
```

Convert with local MinerU:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache convert --pending --converter mineru-local --json
```

Use cloud batch conversion only when network and `MINERU_API_KEY` are ready:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache convert --pending --converter mineru-api-batch --batch-size 20 --jobs 4 --json
```

## Inspection

Resolve a paper:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache resolve <id-prefix-or-title> --json
```

Read metadata:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache get <paper-id-or-query> --json
```

Inspect artifacts:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache inspect <paper-id-or-query> --json
```

## AI Repair And Extraction

Use AI repair only with provider configuration present:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache repair --target metadata --dry-run --json
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache repair --json
```

Generate structured summaries:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache extract summary --paper <paper-id-or-query> --json
```

For large batches, keep command scope explicit:

```bash
uv run paper --library /Volumes/PHILIPS/programs/paper-cli-cache extract summary --collection physics/strong-field-qed --limit 20 --json
```

## Batch Completion

Before ending a batch:

1. Run `status --json`.
2. Run `doctor --strict --json`.
3. Check `git status --short`.
4. Update `TODO.md` with the batch source, counts, failures, and next steps.
5. If publishing, confirm PDFs and derived artifacts are allowed by `docs/publication-policy.md`.

