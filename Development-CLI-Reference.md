# Development: CLI reference

[← Development](Development)

Every `npdb` command and option. Run `npdb <command> --help` (or `-h`) for the same information in the terminal.

```mermaid
flowchart TD
    NPDB[npdb] --> DOWNLOAD[download TSV]
    NPDB --> STANDARDIZE[standardize bids]
    NPDB --> REPAIR[repair bids / recover]
    NPDB --> CONVERT[convert bagel]
    CONVERT --> LOCAL[local BIDS]
    CONVERT --> PROVIDER[provider fetch]
    LOCAL --> PIPELINE[shared validation, annotation, JSON-LD]
    PROVIDER --> PIPELINE
```

```text
npdb
├── download                 Download imaging data from a Neurobagel query-results TSV
├── standardize
│   └── bids                 Standardize participants.tsv / participants.json
├── repair
│   ├── bids                 Plan (or --apply) safe BIDS repairs
│   └── recover              Roll back the latest incomplete repair
└── convert
    └── bagel
        ├── local            Local BIDS dataset            -> Neurobagel JSON-LD
        ├── gitea            NeuroData dataset            -> Neurobagel JSON-LD
        ├── git              Any git repository            -> Neurobagel JSON-LD
        ├── kaggle           Kaggle dataset                -> Neurobagel JSON-LD
        ├── mendeley         Mendeley Data dataset         -> Neurobagel JSON-LD
        ├── midrc            MIDRC dataset/GUID/manifest   -> Neurobagel JSON-LD
        ├── openneuro        OpenNeuro dataset             -> Neurobagel JSON-LD
        ├── zenodo           Zenodo record                 -> Neurobagel JSON-LD
        └── figshare         Figshare article/collection   -> Neurobagel JSON-LD
```

- [`npdb download`](#npdb-download)
- [`npdb standardize bids`](#npdb-standardize-bids)
- [`npdb repair bids`](#npdb-repair-bids)
- [`npdb repair recover`](#npdb-repair-recover)
- [`npdb convert bagel` (shared options)](#npdb-convert-bagel-shared-options)
- [`npdb convert bagel` (per command)](#npdb-convert-bagel-per-command)

## `npdb download`

```bash
npdb download [OPTIONS] QUERY_RESULTS
```

| Argument / option | Default | Description |
|-------------------|---------|-------------|
| `QUERY_RESULTS` | required | Query-results TSV exported from the Neurobagel query tool. |
| `--output-dir`, `-o` | current directory | Where to save files. |
| `--derivatives / --no-derivatives` | derivatives | Download derivatives of the selected raw data (git mode). |
| `--max-workers` | 4 | Parallel HTTP downloads. |
| `--verify-ssl / --no-verify-ssl` | verify | SSL verification towards NeuroData (git mode). |
| `--verbose`, `-v` | off | Print each git command. |

```bash
npdb download --no-verify-ssl results.tsv -o ./my-cohort
```

Details: [Download internals](Development-Download-Internals).

## `npdb standardize bids`

```bash
npdb standardize bids [OPTIONS] BIDS_DIR
```

| Argument / option | Default | Description |
|-------------------|---------|-------------|
| `BIDS_DIR` | required | BIDS root containing `participants.tsv`. |
| `--mode` | `manual` | `manual`, `auto` or `full-auto` (no `assist`). |
| `--dry-run` | off | Print changes without writing. |
| `--no-new-columns` | off | Do not add missing standard columns. |
| `--keep-annotations` | off | Keep the Neurobagel `Annotations` block in `participants.json`. |
| `--phenotype-dict` | bundled | Phenotype dictionary JSON. |
| `--header-map` | none | Header map JSON. |
| `--headless / --headed` | headless | Browser visibility (automated modes). |
| `--timeout` | 300 | Seconds per automation step. |
| `--artifacts-dir` | none | Screenshots and traces (automated modes). |
| `--ai-provider`, `--ai-model` | none | LLM, e.g. `ollama` / `neural-chat`. |

```bash
npdb standardize bids ./my-bids --dry-run
```

Details: [Participants standardization](Development-Standardization).

## `npdb repair bids`

```bash
npdb repair bids [OPTIONS] DATASET
```

| Argument / option | Default | Description |
|-------------------|---------|-------------|
| `DATASET` | required | BIDS root to inspect. |
| `--apply` | off | Apply safe planned repairs (otherwise read-only). |
| `--dry-run` | on | Explicit read-only plan. |
| `--bids-severity-threshold` | `warning` | Highest allowed severity after repairs: `info`, `warning`, `error`. |
| `--format` | `human` | `human` or `json`. |
| `--bids-version` | none | Version to supply when missing/invalid; `latest` resolves online. |
| `--suffix-alias OLD=NEW` | none | Explicit suffix rename; repeatable. |

```bash
npdb repair bids ./my-bids --apply --bids-version latest
```

## `npdb repair recover`

```bash
npdb repair recover [OPTIONS] DATASET
```

| Argument / option | Default | Description |
|-------------------|---------|-------------|
| `DATASET` | required | BIDS root with an incomplete repair journal. |
| `--format` | `human` | `human` or `json`. |

Details for both repair commands: [BIDS validation and repair](Development-BIDS-Repair).

## `npdb convert bagel` (shared options)

All `npdb convert bagel` commands accept:

| Option | Default | Description |
|--------|---------|-------------|
| `--mode` | `manual` | `manual`, `assist`, `auto`, `full-auto`. See [annotation modes](Development-Ingestion#annotation-modes). |
| `--extend-modalities / --neurobagel-modalities` | extend | Use NeuroPoly imaging modality mappings, or stock Neurobagel only. |
| `--phenotype-dict` | bundled | Phenotype dictionary JSON for prefill. |
| `--header-map` | none | Header map JSON. |
| `--bids-version` | none | `BIDSVersion` to supply when missing/invalid; `latest` allowed. |
| `--suffix-alias OLD=NEW` | none | Explicit BIDS suffix rename; repeatable. |
| `--bids-severity-threshold` | `warning` | Final validation gate after repairs. |
| `--headless / --headed` | headless | Browser visibility (automation modes). |
| `--timeout` | 300 | Seconds per automation step. |
| `--artifacts-dir` | none | Screenshots and traces. |
| `--ai-provider`, `--ai-model` | none | LLM for suggestions and unknown suffixes. |

## `npdb convert bagel` (per command)

| Command | Arguments | Extra options |
|---------|-----------|---------------|
| `local` | `INPUT_DIR ONLINE_URL OUTPUT` | `--access-type` (default `restricted`) |
| `gitea` | `DATASET OUTPUT` (name under the `datasets` organization) | `--verify-ssl / --no-verify-ssl` |
| `git` | `REPOSITORY OUTPUT` (URL or path) | `--cache-dir` (optional) |
| `kaggle` | `DATASET OUTPUT` (`user/dataset_name`) | `--cache-dir` (**required**) |
| `mendeley` | `DATASET OUTPUT` (ID or DOI) | `--token`, `--cache-dir` (optional) |
| `midrc` | `MANIFEST OUTPUT` (Discovery URL/ID, GUID or manifest path) | `--credentials-path`, `--endpoint`, `--cache-dir` (required for Discovery) |
| `openneuro` | `DATASET OUTPUT` (e.g. `ds002799`) | `--tag`, `--metadata-only / --full-download`, `--cache-dir` (optional) |
| `zenodo` | `RECORD OUTPUT` (ID or DOI) | `--cache-dir` (archive-only/large), `--token` |
| `figshare` | `ARTICLE OUTPUT` (ID, DOI or collection DOI) | `--token`, `--cache-dir` |

```bash
npdb convert bagel local ./my-bids https://example.org/my-bids ./out --access-type public
npdb convert bagel gitea whole-spine ./out --mode assist --headed
npdb convert bagel openneuro ds002799 ./out --mode auto
```

Details: [Ingestion](Development-Ingestion), [Providers](Development-Providers), [Provider framework](Development-Provider-Framework).
