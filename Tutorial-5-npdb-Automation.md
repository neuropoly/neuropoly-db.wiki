# Curate external datasets with npdb

This part is for **curators**. Many useful datasets live outside NeuroPoly: OpenNeuro, Zenodo, Kaggle, Mendeley Data, Figshare, MIDRC, or plain git repositories. `npdb` fetches them, fixes their structure, and converts them for Neurobagel, with as little manual work as you allow it.

Complete [Part 4](Tutorial-4-NeuroGitea-to-Neurobagel) first; the same pipeline runs here, only the source changes.

```mermaid
flowchart TD
    SOURCE[External dataset] --> INSTALL[Install provider extra]
    INSTALL --> ACCESS[Set provider credentials / cache]
    ACCESS --> FETCH[npdb convert bagel provider]
    FETCH --> PREP[Unpack and prepare BIDS layout]
    PREP --> REPAIR[Validate and repair]
    REPAIR --> ANNOTATE{Choose annotation mode}
    ANNOTATE -->|assist| CONFIRM[Confirm each browser action]
    ANNOTATE -->|auto| REVIEW[Review proposed edits]
    ANNOTATE -->|full-auto| PROV[Review provenance after run]
    CONFIRM --> EXPORT[Neurobagel JSON-LD]
    REVIEW --> EXPORT
    PROV --> EXPORT
    EXPORT --> TEST[Test on local node]
    TEST --> SUBMIT[Submit to seed datasets]
```

## 1. Fetch and convert a public OpenNeuro dataset

```bash
npdb convert bagel openneuro ds002799 ./out --mode assist --headed
```

`npdb` downloads the metadata, unpacks and reorganizes it (e.g. moves `rawdata/` to the root, creates a `participants.tsv` if missing), validates and repairs it, then opens the annotation tool. See [Provider framework](Development-Provider-Framework#preparation).

## 2. Let npdb propose the annotations

```bash
npdb convert bagel openneuro ds002799 ./out --mode auto \
    --ai-provider ollama --ai-model neural-chat
```

In `auto` mode, `npdb` proposes edits and you accept or reject each one. In `full-auto`, it decides alone and writes **provenance files**: always review them. See [Annotation modes](Development-Ingestion#annotation-modes).

## 3. Fix structure problems explicitly

When validation reports problems, plan and apply repairs yourself:

```bash
npdb repair bids ./out/<staged-dataset> --dry-run
npdb repair bids ./out/<staged-dataset> --apply --bids-version latest --suffix-alias T2s=T2star
```

If an apply is interrupted, roll it back with `npdb repair recover ./out/<staged-dataset>`. See [BIDS validation and repair](Development-BIDS-Repair).

## 4. Large downloads and credentials

Large sources need a cache folder, and private data needs a token. Provider commands read the environment, so export your `.env` first:

```bash
set -a; source .env; set +a
export NP_NPDB_CACHE_DIR="$HOME/.cache/npdb-downloads"
npdb convert bagel kaggle user/dataset_name ./out
npdb convert bagel mendeley yd695ynbdz ./out --mode full-auto --headless --bids-version latest
```

Per-provider variables: [Providers](Development-Providers). MIDRC needs registration and a credentials file: [MIDRC](Development-Provider-MIDRC).

## 5. Test and submit

Same as [Part 4, steps 5 and 6](Tutorial-4-NeuroGitea-to-Neurobagel#5-test-on-your-node).

All commands and options: [CLI reference](Development-CLI-Reference).
