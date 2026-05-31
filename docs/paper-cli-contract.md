# paper-cli Contract For This Library

This document summarizes the upstream `paper-cli` contract that agents should rely on in this repository.

## Library Root

```text
paper-cli-cache/
  paper-cli.yaml
  collections/
  inbox/
  indexes/
```

## Paper Bundle

```text
<paper-bundle>/
  paper.yaml
  original.pdf
  paper.md
  images/
  conversion.json
  repair.json
  extracts/
    summary/
      summary.json
      summary.md
      source-map.json
  raw/
    mineru/
  backups/
  notes/
    README.md
```

Not every file exists at every stage. Imported but unconverted bundles usually contain `paper.yaml` and `original.pdf`; converted bundles add `paper.md`, `images/`, `raw/mineru/`, and `conversion.json`.

## `paper.yaml`

`paper.yaml` is the canonical paper record. The stable `id` is independent of the folder name. Folder names may change after better metadata arrives.

Important fields:

- `id`
- `name`
- `collection`
- `metadata.title`
- `metadata.creators`
- `metadata.year`
- `metadata.doi`
- `metadata_sources`
- `metadata_confidence`
- `source`
- `status`
- `naming`

## `conversion.json`

`conversion.json` records the most recent conversion attempt:

- `converter`
- `ok`
- `state`
- `attempt`
- `submitted_at`
- `converted_at`
- `error`
- `raw_output_dir`
- `markdown`
- `images`
- optional MinerU batch fields such as `batch_id`, `data_id`, and `remote_state`

## Indexes

`indexes/papers.jsonl` is rebuildable from bundles. Treat it as an index, not the only source of truth.

`indexes/jobs.jsonl` is append-only conversion job history.

## Command Surface

Core commands:

```bash
paper init <library-dir>
paper import <pdf-or-folder> --collection <path>
paper import <pdf-or-folder> --inbox
paper convert --pending
paper convert --pending --dry-run
paper list
paper resolve <id-or-query>
paper get <id-or-query>
paper inspect <id-or-query>
paper status
paper doctor
paper doctor --strict
paper repair
paper extract summary
```

Use `--json` whenever an agent needs reliable output.

