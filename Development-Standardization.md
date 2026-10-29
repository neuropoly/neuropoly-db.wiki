# Development: participants standardization

[← Development](Development)

`npdb standardize bids` cleans up the `participants.tsv` of a BIDS dataset so it can be annotated for Neurobagel. It:

- renames column headers to a standard (the Neurobagel standard by default),
- adds missing standard columns (e.g. `age`, `sex`) with empty values,
- creates or updates `participants.json` with descriptions of the standardized columns.

```mermaid
flowchart TD
  INPUT[participants.tsv] --> MAP[Header aliases / header map]
  DICT[Phenotype dictionary + ontology context] --> MATCH[Match input columns and values]
  MAP --> MATCH
  MATCH --> MODE{Mode}
  MODE -->|manual| STATIC[Deterministic mappings only]
  MODE -->|auto| FUZZY[Fuzzy matches above threshold]
  MODE -->|full-auto| LENIENT[More permissive automated matches]
  STATIC --> OUTPUT[participants.tsv + participants.json]
  FUZZY --> REVIEW[Review edits + provenance]
  LENIENT --> REVIEW
  REVIEW --> OUTPUT
  DRYRUN[--dry-run] -. preview only .-> OUTPUT
```

It **edits the dataset in place**. Use `--dry-run` to preview.

- [Usage](#usage)
- [Modes](#modes)
- [Phenotype dictionary (`--phenotype-dict`)](#phenotype-dictionary---phenotype-dict)
- [Header map (`--header-map`)](#header-map---header-map)
- [Examples](#examples)

## Usage

```bash
npdb standardize bids <bids_dir> [--mode manual|auto|full-auto] [--dry-run]
```

![npdb standardize bids --help](images/dev/npdb_standardize_bids.png)

| Option                                                      | Effect                                                                             |
| ----------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `--mode`                                                  | `manual` (default), `auto` or `full-auto`. `assist` is not supported here. |
| `--dry-run`                                               | Print the changes without writing files.                                           |
| `--no-new-columns`                                        | Do not add missing standard columns.                                               |
| `--keep-annotations`                                      | Keep the Neurobagel `Annotations` block in `participants.json`.                |
| `--phenotype-dict`                                        | Custom [phenotype dictionary](#phenotype-dictionary---phenotype-dict).              |
| `--header-map`                                            | Custom [header map](#header-map---header-map).                                      |
| `--headless/--headed`, `--timeout`, `--artifacts-dir` | Browser automation settings for automated modes.                                   |
| `--ai-provider`, `--ai-model`                           | LLM used by automated modes (e.g. `ollama` / `neural-chat`).                   |

> [!WARNING]
> `auto` and `full-auto` need the `playwright` chromium dependencies installed:
>
> ```bash
> uv run playwright install --with-deps chromium
> ```

## Modes

> [!IMPORTANT]
> Automated modes follow the Neurobagel annotation standard (a small extension of BIDS) for [participant phenotype files](https://neurobagel.org/user_guide/data_prep/). They use language models; **there is no guarantee the output is correct. Always review it.**

### `--mode manual` (default)

Only deterministic matches from the bundled or user-provided [phenotype dictionary](#phenotype-dictionary---phenotype-dict) and [header map](#header-map---header-map). Columns that cannot be matched are left untouched and treated as distinct descriptors.

### `--mode auto`

Fuzzy matching against the mappings; only matches above a threshold (usually `0.7`) are kept.

### `--mode full-auto`

Same pipeline as `auto` with a more lenient threshold, accepting more matches.

> [!IMPORTANT]
> This mode writes **provenance files** describing the choices made by the language models. Review them after every run.

## Phenotype dictionary (`--phenotype-dict`)

The phenotype dictionary maps wanted output descriptors (`age` rather than `age_years`, `participant_id` rather than `subject_id`, ...) to their input variants, and gives each a `confidence`. The bundled default is [`src/npdb/resources/phenotype_mappings.json`](https://github.com/neuropoly/neuropoly-db/blob/main/src/npdb/resources/phenotype_mappings.json).

```json
{
  "mappings": { ... },
  "@context": { ... }
}
```

### Mappings

```json
{
  "mappings": {
    "wanted_descriptor": {
      "aliases": [ ... ],
      "confidence": ...,
      "variable": "...",
      "format": "...",
      "variableType": "...",
      "levels": { ... },
      "note": "..."
    }
  }
}
```

| Field                 | Description                                                                                   | Required |
| --------------------- | --------------------------------------------------------------------------------------------- | -------- |
| `wanted_descriptor` | Column name in the output `participants.tsv`.                                               | yes      |
| `aliases`           | Input variants that map to this descriptor.                                                   | yes      |
| `confidence`        | Number between 0 and 1: importance of this descriptor when several descriptors share aliases. | yes      |
| `variable`          | Ontology term for the descriptor, see [context](#context-and-ontologies).                      | no       |
| `format`            | Ontology-compliant value format.                                                              | no       |
| `variableType`      | `Identifier`, `Continuous` or `Categorical`.                                            | no       |
| `levels`            | Allowed values of a `Categorical` variable, see [below](#categorical-variables).             | no       |
| `note`              | Free-text documentation; not used by the process.                                             | no       |

Example for `participant_id`, with maximal confidence so it always wins:

```json
{
  "participant_id": {
    "aliases": [
      "participant-id",
      "subject", "subject_id", "subject-id",
      "sub", "sub_id", "sub-id",
      "subj", "subj_id", "subj-id",
      "subid", "pid", "id", "identifier"
    ],
    "confidence": 1.0,
    "variable": "nb:ParticipantID",
    "variableType": "Identifier",
    "note": "Unique participant identifier."
  }
}
```

### Categorical variables

`levels` maps each accepted value to an ontology term and a label. Example from the default dictionary:

```json
{
  "sex": {
    "variable": "nb:Sex",
    "confidence": 0.95,
    "variableType": "Categorical",
    "aliases": ["gender", "biological_sex"],
    "levels": {
      "M": { "termURL": "snomed:248153007", "label": "Male" },
      "F": { "termURL": "snomed:248152002", "label": "Female" },
      "O": { "termURL": "snomed:32570681000036106", "label": "Other" }
    }
  }
}
```

### Context and ontologies

Ontologies keep equivalent columns unique (`age` vs `age_years`) and categorical values consistent (`male` vs `M`). The `@context` field maps prefixes to ontology URLs. Recommended:

```json
{
  "@context": {
    "nb": "http://neurobagel.org/vocab/",
    "ncit": "http://ncicb.nci.nih.gov/xml/owl/EVS/Thesaurus.owl#",
    "nidm": "http://purl.org/nidash/nidm#",
    "snomed": "http://purl.bioontology.org/ontology/SNOMEDCT/"
  }
}
```

| Ontology      | Browse terms                                                                                                                                                            |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Neurobagel    | [https://github.com/neurobagel/communities/blob/main/configs/Neurobagel/config.json](https://github.com/neurobagel/communities/blob/main/configs/Neurobagel/config.json) |
| NCI Thesaurus | [https://evsexplore.semantics.cancer.gov/evsexplore/welcome](https://evsexplore.semantics.cancer.gov/evsexplore/welcome)                                                 |
| NIDM          | [https://github.com/incf-nidash/nidm-specs](https://github.com/incf-nidash/nidm-specs)                                                                                   |
| SNOMED CT     | [https://snomedbrowser.org](https://snomedbrowser.org)                                                                                                                   |

## Header map (`--header-map`)

A JSON file listing, for each wanted output header, the input variants to rename:

```json
{
  "age": ["age", "age_years", "years_old"],
  "sex": ["sex", "gender"]
}
```

Any of `age`, `age_years` or `years_old` becomes `age`; `sex` or `gender` becomes `sex`. The same option exists on `npdb convert bagel` commands.

## Examples

```bash
# Preview what would change
npdb standardize bids ./my-bids --dry-run

# Apply deterministic standardization without adding empty columns
npdb standardize bids ./my-bids --no-new-columns

# Custom vocabulary for a lab-specific participants.tsv
npdb standardize bids ./my-bids --phenotype-dict ./phenotypes.json --header-map ./headers.json

# Fuzzy matching with an LLM, browser visible
npdb standardize bids ./my-bids --mode auto --ai-provider ollama --ai-model neural-chat --headed
```
