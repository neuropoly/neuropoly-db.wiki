# Development: providers

[← Development](Development) · Infrastructure: [Provider framework](Development-Provider-Framework)

Where datasets can come from, and how to use each source. Every provider downloads into `<output>/<provider>_<dataset_id>`, then runs the shared [conversion pipeline](Development-Ingestion). How providers work internally (unpacking, preparation, cache rule, adding a provider) is in [Provider framework](Development-Provider-Framework).

```mermaid
flowchart TD
	INPUT[Dataset identifier] --> SOURCE{Where is it hosted?}
	SOURCE -->|NeuroPoly forge| GITEA[NeuroData]
	SOURCE -->|Git URL / path| GIT[Git]
	SOURCE -->|Dataset handle| KAGGLE[Kaggle]
	SOURCE -->|Dataset ID / DOI| MENDELEY[Mendeley Data]
	SOURCE -->|Discovery ID / GUID / manifest| MIDRC[MIDRC]
	SOURCE -->|dsXXXXXX| OPENNEURO[OpenNeuro]
	SOURCE -->|Record / DOI| ZENODO[Zenodo]
	SOURCE -->|Article / collection DOI| FIGSHARE[Figshare]
	GITEA --> SHARED[Shared BIDS preparation and conversion]
	GIT --> SHARED
	KAGGLE --> SHARED
	MENDELEY --> SHARED
	MIDRC --> SHARED
	OPENNEURO --> SHARED
	ZENODO --> SHARED
	FIGSHARE --> SHARED
	SHARED --> JSONLD[Neurobagel JSON-LD]
```

| Provider                                      | Command                               | Identifier                            | Dependencies         | Credentials                                           | Cache                  |
| --------------------------------------------- | ------------------------------------- | ------------------------------------- | -------------------- | ----------------------------------------------------- | ---------------------- |
| [NeuroData](Development-Provider-NeuroData)    | `convert bagel gitea`, `download` | dataset name                          | `gitea`            | `NP_GITEA_APP_*` (required)                         | no                     |
| [Git](Development-Provider-Git)                | `convert bagel git`                 | repository URL or path                | `git` (empty)      | `NP_GIT_USER`/`NP_GIT_TOKEN` (private HTTP repos) | optional               |
| [Kaggle](Development-Provider-Kaggle)          | `convert bagel kaggle`              | `user/dataset_name`                 | `kaggle`           | Kaggle API credentials (private data)                 | **required**     |
| [Mendeley Data](Development-Provider-Mendeley) | `convert bagel mendeley`            | dataset ID or DOI                     | `mendeley` (empty) | `NP_MENDELEY_ACCESS_TOKEN` (restricted data)        | optional, verified     |
| [MIDRC](Development-Provider-MIDRC)            | `convert bagel midrc`               | Discovery URL/ID, file GUID, manifest | `midrc`            | `NP_MIDRC_CREDENTIALS` (required)                   | required for Discovery |
| [OpenNeuro](Development-Provider-OpenNeuro)    | `convert bagel openneuro`           | `dsXXXXXX`                          | `openneuro`        | OpenNeuro login (private data)                        | optional               |
| [Zenodo](Development-Provider-Zenodo)          | `convert bagel zenodo`              | record ID or DOI                      | `zenodo`           | `NP_ZENODO_TOKEN` (restricted records)              | accepted               |
| [Figshare](Development-Provider-Figshare)      | `convert bagel figshare`            | article ID, DOI, collection DOI       | `figshare` (empty) | `NP_FIGSHARE_TOKEN` (private data)                  | no                     |

Every provider page follows the same order: **Install** → **Access** → **Download** → **Details**. A section is left out when there is nothing to say (e.g. no Install for core-only providers).

## Common setup

```bash
uv sync --active
cp template.env .env       	# fill in the provider's variables
set -a; source .env; set +a # providers other than NeuroData read the environment only
```

All provider commands share the conversion options (`--mode`, `--bids-version`, `--suffix-alias`, `--bids-severity-threshold`, ...): see [CLI reference](Development-CLI-Reference#npdb-convert-bagel-shared-options).
