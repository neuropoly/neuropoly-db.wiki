# Provider: Kaggle

[← Providers](Development-Providers)

Datasets published on [Kaggle](https://www.kaggle.com/datasets), downloaded with `kagglehub`.

```mermaid
sequenceDiagram
  actor User
  participant CLI as npdb convert bagel kaggle
  participant Auth as Kaggle credentials
  participant API as Kaggle API
  participant Cache as Required cache
  participant Pipeline as Shared conversion
  User->>CLI: user/dataset + cache path
  CLI->>Auth: Read kagglehub credentials
  CLI->>API: Download complete dataset
  API-->>Cache: Dataset files
  CLI->>Cache: Unpack and prepare BIDS root
  CLI->>Pipeline: Validate, annotate, export
  Pipeline-->>User: JSON-LD output
```

## Install

```bash
uv sync --active --extra kaggle
```

## Access

- Public datasets: nothing to do.
- Private datasets: create an API token in your Kaggle account settings and expose it the way `kagglehub` expects (`KAGGLE_USERNAME`/`KAGGLE_KEY`, or `~/.kaggle/kaggle.json`):

  ```bash
  export KAGGLE_USERNAME=<user> KAGGLE_KEY=<key>
  ```

  `npdb` does not read `NP_KAGGLE_USERNAME`/`NP_KAGGLE_KEY` itself.

## Download

A cache is **required**: Kaggle datasets are downloaded whole and can be large.

```bash
npdb convert bagel kaggle <user/dataset_name> <output> --cache-dir <cache> [conversion options]

npdb convert bagel kaggle user/dataset_name ./out --cache-dir "$HOME/.cache/npdb-downloads"
NP_NPDB_CACHE_DIR="$HOME/.cache/npdb-downloads" npdb convert bagel kaggle user/dataset_name ./out --mode auto
```

## Details

- Files are downloaded under `<cache>/kaggle/`, then [unpacked and prepared](Development-Provider-Framework#unpacking) and converted.
- Without a cache the command stops with *A cache directory is required for this provider*.
