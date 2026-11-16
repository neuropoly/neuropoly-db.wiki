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

`npdb` bundles [`bids-validator-rs`](https://github.com/rordenlab/bids-validator-rs)
from the pinned [source submodule](../tools/bids-validator-rust/) or an
acquired release. The [`validator builder`](../tools/build_validator.py) and
[`wheel builder`](../tools/build_wheels.py) package the matching executable,
schema, identity, and provenance. The default
`auto` acquisition order is:

1. The latest stable GitHub release compatible with the target platform.
2. The latest AppVeyor build, if its artifact is compatible and its
   source-bound provenance matches the exact source commit and matching
   schema/notices. The helper records archive and executable SHA-256 hashes in
   the bundle inventory, which the runtime verifies.
3. A native build from the pinned source submodule.
4. A supported cross-build from that source; Windows builds from Linux use
   cargo-xwin when available, while other Rust cross-targets require a
   configured target linker.

> [!IMPORTANT]
> Use `--validator-source github`, `appveyor`, or `local` to select only that
> route. The `NPDB_VALIDATOR_SOURCE` and `NPDB_VALIDATOR_VERSION` environment
> variables provide the same selections.

## Specialist reference

- [Provider contract and preparation](Development-Provider-Framework#reference)
- [Download backend selection](Development-Download-Internals)
