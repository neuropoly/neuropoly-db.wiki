# Development: ingestion into Neurobagel

[← Development](Development)

How to turn a BIDS dataset into Neurobagel JSON-LD files with `npdb convert bagel`, then serve them on a Neurobagel node. For datasets hosted outside NeuroPoly (OpenNeuro, Zenodo, ...), see [Providers](Development-Providers); they use the same pipeline.

```mermaid
flowchart TD
  SOURCE{Dataset location} -->|already local| LOCAL[npdb convert bagel local]
  SOURCE -->|NeuroGitea| GITEA[npdb convert bagel gitea]
  SOURCE -->|other provider| PROVIDER[npdb convert bagel provider]
  LOCAL --> CHECK[BIDS validate and repair]
  GITEA --> FETCH[Fetch, unpack, prepare]
  PROVIDER --> FETCH
  FETCH --> CHECK
  CHECK --> STANDARDIZE[Standardize participant metadata]
  STANDARDIZE --> MODE{Annotation mode}
  MODE -->|manual / assist / auto / full-auto| ANNOTATE[Neurobagel annotation]
  ANNOTATE --> EXPORT[JSON-LD output]
  EXPORT --> NODE[Test node, then submit]
```

- [Choose the entry point](#choose-the-entry-point)
- [What the pipeline does](#what-the-pipeline-does)
- [Local BIDS datasets](#local-bids-datasets)
- [Datasets hosted on NeuroGitea](#datasets-hosted-on-neurogitea)
- [Annotation modes](#annotation-modes)
- [Extending imaging modality support](#extending-imaging-modality-support)
- [Publishing the output](#publishing-the-output)
- [Examples](#examples)

## Choose the entry point

| If your dataset... | Use |
|--------------------|-----|
| is already on your machine or on shared storage (e.g. Duke) | `npdb convert bagel local` |
| is a repository in the `datasets` organization on NeuroGitea | `npdb convert bagel gitea` |
| is any other git repository | `npdb convert bagel git` ([Git provider](Development-Provider-Git)) |

## What the pipeline does

```text
fetch (gitea/providers only) -> unpack -> prepare -> BIDS validation + repair
  -> participants standardization -> Neurobagel annotation -> bagel JSON-LD export
```

- **BIDS validation and repair.** The pipeline runs the Rust validator, applies supported structural repairs, and validates again. It prints final info/warning/error counts and the path of a detailed JSON manifest saved beside the repair journal. By default, conversion fails if errors remain. `--bids-severity-threshold info|warning|error` sets the highest allowed severity at the final check only (default: `warning`). See [BIDS validation and repair](Development-BIDS-Repair).

> [!WARNING]
> Local conversion **can rename files and edit metadata in the input dataset**. Keep a separate copy of the source when needed, and inspect the plan first with `npdb repair bids <dataset> --dry-run`.

## Local BIDS datasets

### Prerequisites

1. A [development environment](Development-Environment-Setup), including the native Rust validator.
2. For `--mode assist|auto|full-auto`: the `annotation-automation` extra and Playwright Chromium.
3. A Neurobagel node to test the output on, see [Neurobagel deployment](Development-Neurobagel-Deployment).

### Command

```bash
npdb convert bagel local <input_dir> <online_url> <output_dir> [--access-type <value>]
```

| Argument | Meaning |
|----------|---------|
| `<input_dir>` | Root of the local BIDS dataset. |
| `<online_url>` | Written into the `RepositoryURL` and `AccessLink` fields. Use a stable landing page, repository URL or DOI page that explains how users can get or request the dataset. |
| `<output_dir>` | Where the JSON-LD files are written. |
| `--access-type` | Access conditions recorded in the metadata. Default `restricted`; use `public` when appropriate. |

![npdb convert bagel local --help](images/dev/npdb_convert_bagel_local.png)

## Datasets hosted on NeuroGitea

### Prerequisites

1. The `gitea` extra (included in `all` and `download`).
2. A NeuroGitea account with an SSH key and token: follow the user guide [docs/get-access.md](https://github.com/neuropoly/neuropoly-db/blob/main/docs/get-access.md).
3. In `.env`:

   | Variable | Value |
   |----------|-------|
   | `NP_GITEA_APP_URL` | `https://data.neuro.polymtl.ca` (or another Forgejo instance) |
   | `NP_GITEA_APP_USER` | your NeuroGitea username |
   | `NP_GITEA_APP_TOKEN` | your NeuroGitea token |

### Command

```bash
npdb convert bagel gitea <dataset> <output_dir>
```

`<dataset>` is the repository name under the `datasets` organization (e.g. `whole-spine`). The repository is cloned (metadata only, no annex content) and passed to the local pipeline. `RepositoryURL` and the access type are read from the repository.

![npdb convert bagel gitea --help](images/dev/npdb_convert_bagel_gitea.png)

## Annotation modes

Every `npdb convert bagel` command supports the same `--mode` values.

### `--mode manual` (default)

Datasets must be annotated following the [manual Neurobagel procedure](https://neurobagel.org/user_guide/dataset_description/). The command prompts you for the required files and information at each step.

### `--mode assist`

Uses [Playwright](https://playwright.dev/) to drive the [Neurobagel annotation tool](https://annotate.neurobagel.org), asking you to **confirm each action and its result**. Prepare the dataset first:

1. [Format `dataset_description.json`](https://neurobagel.org/user_guide/dataset_description/).
2. [Format `participants.tsv`](https://neurobagel.org/user_guide/data_prep/) (or run [`npdb standardize bids`](Development-Standardization)). `npdb` adds pathologies and diseases to Neurobagel; see `config/categorical_terms.json` for supported terms and aliases.
3. [Validate the imaging data structure](https://neurobagel.org/user_guide/preparing_imaging_data/). `npdb` adds modalities and imaging techniques; see `config/neuropoly_imaging_modalities.json` and `config/imaging_extensions.json`.

Use `--headed` to watch the browser, `--timeout` to change the per-step timeout (default 300 s), and `--artifacts-dir` to keep screenshots and traces.

### `--mode auto`

Same automation as `assist`, plus fuzzy matching to propose edits to `dataset_description.json` and `participants.tsv`. You **confirm or reject each proposed edit**.

> [!IMPORTANT]
> Check the [Neurobagel requirements](https://neurobagel.org/user_guide/dataset_description/) so all required metadata fields exist before running this mode.

### `--mode full-auto`

Same as `auto` **without any confirmation**. Files are edited automatically.

> [!IMPORTANT]
> This mode writes **provenance files** describing the choices made by the language models. Review them and the edited files after every run. There is no guarantee the output is correct.

### AI options

`--ai-provider` and `--ai-model` (e.g. `ollama` / `neural-chat`) enable LLM suggestions in `auto` and `full-auto` and for unknown imaging suffixes.

## Extending imaging modality support

Neurobagel's `bagel` natively supports 8 BIDS suffixes (`T1w`, `T2w`, `dwi`, `bold`, `asl`, `eeg`, `meg`, `pet`). NeuroPoly datasets often use others (`TEM`, `BF`, `PLI`, `UNIT1`, `T2star`, ...). `--extend-modalities` (the **default**) resolves them instead of failing; pass `--neurobagel-modalities` to keep stock behavior.

### Resolution order

| Priority | Source | Description |
|----------|--------|-------------|
| 1 | Extensions cache | Already-resolved suffixes in `config/imaging_extensions.json`; no I/O. |
| 2 | NeuroPoly vocabulary | `config/neuropoly_imaging_modalities.json`, the 13 custom `nb:` terms. |
| 3 | NIDM aliases | Hardcoded MRI variants mapped to standard NIDM terms (`UNIT1`, `MP2RAGE`, `T1map`, `T2starmap`, `SWI`, `angio`, ...). |
| 4 | LLM | With `--ai-provider` and `--ai-model`, an LLM proposes an IRI. New `nb:` terms are added to the NeuroPoly vocabulary file. |
| 5 | Generic fallback | `nb:Custom{Suffix}Image`; always succeeds. |

To rename suffixes explicitly instead, use `--suffix-alias OLD=NEW` (repeatable); this is a BIDS file rename handled by the [repair workflow](Development-BIDS-Repair), independent of the vocabulary.

### NeuroPoly vocabulary

| BIDS suffix | IRI | Label |
|-------------|-----|-------|
| `BF` | `nb:BrightFieldMicroscopy` | Bright-field microscopy |
| `DF` | `nb:DarkFieldMicroscopy` | Dark-field microscopy |
| `PC` | `nb:PhaseContrastMicroscopy` | Phase-contrast microscopy |
| `DIC` | `nb:DifferentialInterferenceContrastMicroscopy` | Differential interference contrast microscopy |
| `FLUO` | `nb:FluorescenceMicroscopy` | Fluorescence microscopy |
| `CONF` | `nb:ConfocalMicroscopy` | Confocal microscopy |
| `PLI` | `nb:PolarisedLightImaging` | Polarised light imaging |
| `TEM` | `nb:TransmissionElectronMicroscopy` | Transmission electron microscopy |
| `SEM` | `nb:ScanningElectronMicroscopy` | Scanning electron microscopy |
| `uCT` | `nb:MicroComputedTomography` | Micro-computed tomography |
| `OCT` | `nb:OpticalCoherenceTomography` | Optical coherence tomography |
| `CARS` | `nb:CoherentAntiStokesRamanSpectroscopyMicroscopy` | CARS microscopy |
| `T2star` | `nb:T2StarWeighted` | T2\*-weighted image |

To add terms, see [Custom imaging modality vocabulary](Development-Neurobagel-Node-Management#custom-imaging-modality-vocabulary).

### `vocab_extension_pending` warnings

If a new term cannot be written to the vocabulary file (permission error, invalid IRI from the LLM, ...), the run ledger entry contains:

```json
{
  "status": "success",
  "vocab_extension_pending": [
    "vocab_extension_pending: could not promote 'XMod' → 'nb:XModality' into config/neuropoly_imaging_modalities.json: [Errno 13] Permission denied. Add manually."
  ]
}
```

Conversion **still succeeds** and the IRI is in the JSON-LD, but the query tool shows a blank label until the term is [added manually](Development-Neurobagel-Node-Management#adding-a-new-term).

## Publishing the output

1. Test locally: copy the JSON-LD files to `./seed-datasets` (or `LOCAL_GRAPH_DATA`) and [hot-reload](Development-Neurobagel-Node-Management#hot-reloading) your development node.
2. Check the dataset in the query tool (subjects, ages, modalities, labels).
3. Open a pull request adding the files to the [seed datasets repository](https://github.com/neuropoly/neurobagel-datasets), and ask the node administrators to redeploy the public node at <https://data.neuro.polymtl.ca/bagel>.

## Examples

```bash
# Local dataset on Duke, public landing page, preview the repairs first
npdb repair bids /mnt/duke/projects/my-study/bids --dry-run
npdb convert bagel local /mnt/duke/projects/my-study/bids \
    https://data.neuro.polymtl.ca/datasets/my-study ./out --access-type restricted

# NeuroGitea dataset, assisted annotation in a visible browser
npdb convert bagel gitea whole-spine ./out --mode assist --headed

# Fully automated run with an LLM, keeping screenshots for review
npdb convert bagel gitea canproco ./out --mode full-auto \
    --ai-provider ollama --ai-model neural-chat --artifacts-dir ./artifacts

# Supply a missing BIDSVersion and rename a non-standard suffix
npdb convert bagel local ./my-bids https://example.org/my-bids ./out \
    --bids-version latest --suffix-alias T2s=T2star

# Prefill annotations from a custom phenotype dictionary and header map
npdb convert bagel local ./my-bids https://example.org/my-bids ./out \
    --phenotype-dict ./phenotypes.json --header-map ./headers.json

# Strictest gate: fail on any remaining warning or error
npdb convert bagel local ./my-bids https://example.org/my-bids ./out \
    --bids-severity-threshold info
```
