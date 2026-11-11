# Architecture

## Data flow

```mermaid
block-beta
    columns 5

    SOURCE["Local dataset or provider"] space PREP["Fetch and prepare"] space REPAIR["Validate and repair BIDS"]
    space:5
    NODE["GraphDB and APIs"] space JSONLD["Neurobagel JSON-LD"] space ANNOTATE["Standardize and annotate"]
    space:5
    QUERY["Neurobagel query tool"] space TSV["Selected subjects and sessions"] space DOWNLOAD["npdb download"]

    SOURCE --> PREP
    PREP --> REPAIR
    REPAIR --> ANNOTATE
    JSONLD --> NODE
    ANNOTATE --> JSONLD
    NODE --> QUERY
    QUERY --> TSV
    TSV --> DOWNLOAD
```

### Highlights

- **Top 2 rows:** Conversion prepares the Neurobagel catalogue metadata.
- **Last row:** Downloading retrieves data from a Neurobagel query on metadata (from a query-results TSV).

## Component boundaries

### Source code in `src/npdb`

| Component | Responsibility |
|-----------|----------------|
| [`cli/`](../src/npdb/cli/) | Commands, configuration inputs, and user-facing errors. |
| [`managers/`](../src/npdb/managers/), [`factories.py`](../src/npdb/factories.py) | Source access, downloads, and preparation. |
| [`bids_repair.py`](../src/npdb/bids_repair.py) | Conservative structural repairs and recovery. |
| [`annotation/`](../src/npdb/annotation/), [`automation/`](../src/npdb/automation/) | Participant mapping and browser annotation. |
| [`external/`](../src/npdb/external/) | Native validator and external-tool adapters. |
| [`report/`](../src/npdb/report/) | Progress, run ledger, and provenance. |

### Configuration and data

| Component | Responsibility |
|-----------|----------------|
| [`config/`](../config/) | Shared phenotype and imaging vocabularies. |
| [`docker-compose.yml`](../docker-compose.yml), [`neurobagel-recipes/`](../neurobagel-recipes/) | Development node configuration. |
| [`seed-datasets/`](../seed-datasets/) | Released JSON-LD, overlaid by data converted locally in development mode. |

## Native validator contract

`npdb` uses [`bids-validator-rs`](https://github.com/rordenlab/bids-validator-rs), on a [version pinned by a git submodule](../tools/bids-validator-rust/). Scripts that automate building, validation and packaging are available [aside the submodule](../tools/).

**Wheels are built using the [`build_wheels.py`](../tools/build_wheels.py) script, bundling the selected Rust validator and its matching schema and identity. The `bids-validator-rs` version is either built locally or downloaded, in order of priority:**

1. The latest stable GitHub release.
2. Pinned AppVeyor artifact, if available and compatible.
3. Built from source from the submodule.

## Specialist reference

- [Provider contract and preparation](Development-Provider-Framework#reference)
- [Download backend selection](Development-Download-Internals)
