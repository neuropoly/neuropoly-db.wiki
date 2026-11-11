# Development: participants standardization

Standardize `participants.tsv` and its `participants.json` sidecar.

## Prerequisites

- Install [npdb development environment](Development-Environment-Setup).

## Steps

> [!WARNING]
> This command edits the dataset in place. **Keep a copy if needed.**

1. Preview deterministic changes:

   ```bash
   npdb standardize bids ./my-bids --dry-run
   ```

2. Apply:

   ```bash
   npdb standardize bids ./my-bids
   ```

3. Review the TSV and sidecar. In a versioned dataset:

   ```bash
   git -C ./my-bids diff -- participants.tsv participants.json
   ```

Next: [Convert to Neurobagel](Development-Ingestion).

## Reference

### Modes and options

| Choice | Effect |
|--------|--------|
| `manual` (default) | Deterministic mappings; unmatched columns remain distinct. |
| `auto` | Automated mapping with a stricter confidence threshold. |
| `full-auto` | More permissive automated mapping. Review edits and provenance. |
| `--no-new-columns` | Do not add empty standard columns. |
| `--keep-annotations` | Retain the Neurobagel annotations block in the sidecar. |

> [!CAUTION]
> There is no guarantee a mapping obtained via automated modes is scientifically correct or meaningful.

- Assisted standardization via the `assist` mode is not supported by this command.
- Automated modes need Chromium installed for `playwright`:
  
  ```bash
  playwright install --with-deps chromium
  ```

### Header map

Use `--header-map ./headers.json` to standardize subject's phenotypes names accross datasets (aka have them all use `participant_id` instead of `subject-id` or `sub_id`). Each value is an object with an `aliases` list:

```json
{
  "participant_id": {"aliases": ["sub_id", "sub-id", ...]},
  "age": {"aliases": ["age_years", "age_at_scan"]},
  "sex": {"aliases": ["gender"]}
}
```

### Phenotype dictionary

Pass `--phenotype-dict ./phenotypes.json` to customize descriptors associated to different phenotypes.
Start from the bundled
[phenotype dictionary](https://github.com/neuropoly/neuropoly-db/blob/main/src/npdb/resources/phenotype_mappings.json).

```json
{
  "mappings": {
    "age": {
      "aliases": ["age_years"],
      "confidence": 1.0,
      "variable": "nb:Age",
      "variableType": "Continuous"
    }
  },
  "@context": {"nb": "http://neurobagel.org/vocab/"}
}
```

- `aliases` that appear in multiple mappings are resolved in order of `confidence`.
- Categorical phenotypes (`variableType` = "Categorical") must define `levels`.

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
