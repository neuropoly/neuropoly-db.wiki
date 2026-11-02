# Provider: OpenNeuro

[← Providers](Development-Providers)

Datasets from [OpenNeuro](https://openneuro.org), downloaded with `openneuro-py`.

```mermaid
sequenceDiagram
	actor User
	participant CLI as npdb convert bagel openneuro
	participant Client as openneuro-py
	participant OpenNeuro
	participant Prep as Shared preparation
	participant Pipeline as Conversion pipeline
	User->>CLI: dataset ID + options
	CLI->>OpenNeuro: List snapshot files (GraphQL)
	CLI->>Client: Download metadata files into staging
	Client->>OpenNeuro: Request files (authenticated if private)
	OpenNeuro-->>Client: Metadata files
	Client-->>CLI: Downloaded metadata
	CLI->>CLI: Link unfetched imaging files as placeholders
	CLI->>Prep: Unpack and prepare BIDS root
	CLI->>Pipeline: Validate, annotate, export
	Pipeline-->>User: JSON-LD output
```

## Install

```bash
uv sync --active
```

## Access

- Public datasets: nothing to do.
- Private datasets: authenticate `openneuro-py` itself (e.g. `openneuro-py login`).

## Download

```bash
npdb convert bagel openneuro <dsXXXXXX> <output> [conversion options]

npdb convert bagel openneuro ds002799 ./out
npdb convert bagel openneuro ds000102 ./out --tag 00001
npdb convert bagel openneuro ds002799 ./out --mode auto --ai-provider ollama --ai-model neural-chat
npdb convert bagel openneuro ds002799 ./out --full-download
```

## Details

- Files are downloaded into `<output>/openneuro_<dsID>`, then [unpacked and prepared](Development-Provider-Framework#preparation) and converted.
- `--tag` pins a snapshot version; the latest snapshot is used by default.
- By default (`--metadata-only`) only git-tracked files (JSON sidecars, TSV tables, README, CHANGES, `.bidsignore`) are downloaded. Annexed imaging files become dangling symlinks into `.openneuro-unfetched/`, the same shape as an unfetched git-annex clone, which the BIDS validator and `bagel bids` accept. For example, ds000102 drops from about 1.8 GB to under 100 kB.
- `--full-download` fetches every file, including imaging data.
- `--cache-dir` is optional.
