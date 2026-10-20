# Provider: Zenodo

[← Providers](Development-Providers)

Records from [Zenodo](https://zenodo.org), downloaded with `zenodo_get`.

```mermaid
sequenceDiagram
  actor User
  participant CLI as npdb convert bagel zenodo
  participant Zenodo
  participant Fetch as Output staging folder
  participant Prep as Shared preparation
  participant Pipeline as Conversion pipeline
  User->>CLI: record ID / DOI + optional token
  CLI->>Zenodo: Resolve record and request files
  Zenodo-->>Fetch: Record files and archives
  CLI->>Prep: Extract archives and prepare BIDS root
  CLI->>Pipeline: Validate, annotate, export
  Pipeline-->>User: JSON-LD output
```

## Install

```bash
uv sync --active --extra zenodo
```

## Access

- Public records: nothing to do.
- Restricted or embargoed records: a Zenodo access token, passed with `--token` or exported:

  ```bash
  export NP_ZENODO_TOKEN=<token>
  ```

  `npdb` hands it to `zenodo_get` as `ZENODO_ACCESS_TOKEN`.

## Download

```bash
npdb convert bagel zenodo <record_id_or_doi> <output> [conversion options]

npdb convert bagel zenodo <record_id> ./out
npdb convert bagel zenodo 10.5281/zenodo.<record_id> ./out --token "$NP_ZENODO_TOKEN"
```

## Details

- All record files are downloaded into `<output>/zenodo_<record>`, then archives are [extracted](Development-Provider-Framework#unpacking), the dataset prepared and converted.
- `--cache-dir` is accepted, but the current manager downloads straight into the fetch directory. Leave room on the output disk for archives **and** their extracted content.
