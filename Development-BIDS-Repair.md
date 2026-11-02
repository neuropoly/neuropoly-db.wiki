# Development: BIDS validation and repair

[← Development](Development)

`npdb` uses a shared, provider-independent workflow to validate BIDS datasets and fix **structural** problems. It runs automatically inside every `npdb convert bagel` command and is available on its own as `npdb repair bids` and `npdb repair recover`.

```mermaid
flowchart TD
	INPUT[BIDS dataset] --> VALIDATE[Validate and collect findings]
	VALIDATE --> PLAN[Plan supported structural repairs]
	PLAN --> APPLY{Conversion or --apply?}
	APPLY -- no --> REPORT[Show read-only plan]
	APPLY -- yes --> JOURNAL[Back up and journal changes]
	JOURNAL --> REVALIDATE[Validate repaired dataset]
	REVALIDATE --> MANIFEST[Write validation manifest]
	MANIFEST --> GATE{Above severity threshold?}
	GATE -- no --> DONE[Continue / report success]
	GATE -- yes --> FAIL[Report validation failure]
	JOURNAL -. interrupted apply .-> RECOVER[npdb repair recover]
```

- [What gets repaired](#what-gets-repaired)
- [During conversion](#during-conversion)
- [Standalone commands](#standalone-commands)
- [BIDS version](#bids-version)
- [Manifests, journals and recovery](#manifests-journals-and-recovery)
- [Examples](#examples)

## What gets repaired

Supported repairs are structural, not scientific transformations:

- Losslessly wrap a string-valued `Authors` field as one array entry; names are not split or invented.
- Supply a missing `BIDSVersion` only from an explicit user-provided version (see [BIDS version](#bids-version)).
- Add subject/session filename entities from unambiguous enclosing directories.
- Normalize recognized malformed entities and their schema-defined ordering.
- Rename suffixes only through an explicit alias mapping (`--suffix-alias OLD=NEW`), independently of Neurobagel ontology extensions.
- Coordinate associated-file renames and supported explicit path references, such as `IntendedFor`.
- Rewrite case variants of the missing-value marker (for example `N/A`) to `n/a` in a TSV the validator flags with `TSV_VALUE_INCORRECT_TYPE`. Other wrong-type values, including `NA` or empty cells, are left for the user.

Scientific metadata is never inferred. Malformed JSON and ambiguous metadata are reported rather than rewritten.

Validation uses the bundled MIT-licensed [rordenlab/bids-validator-rs](https://github.com/rordenlab/bids-validator-rs) beta (see [Environment setup](Development-Environment-Setup#native-tools)). Standard metadata, TSV and NIfTI-header checks are enabled, so previously accepted datasets may have new errors. Only conservative structural repairs are automated. This beta is not certified complete official-validator parity.

The pinned native schema is 1.2.1 for BIDS 1.11.1. Standalone target selection rejects other versions and non-identical custom schemas before repair; a Python schema cannot retarget the native engine. Use an explicit compatible version offline, not `latest`.

## During conversion

Every `npdb convert bagel` command validates, applies supported repairs, and validates again. The CLI shows the number of applied operations, the final info/warning/error counts, and the path of the detailed JSON manifest. Findings are not dumped into normal output.

- By default, conversion stops with a nonzero exit if errors remain.
- `--bids-severity-threshold info|warning|error` sets the highest allowed severity, checked **only after all repairs** (default: `warning`). Only findings strictly above the threshold fail.

> [!WARNING]
> Repairs can rename files and edit metadata in the working dataset, which for `npdb convert bagel local` is **your source directory**. Keep a copy, or inspect the plan first with `npdb repair bids <dataset> --dry-run`.

## Standalone commands

```bash
npdb repair bids <dataset> --dry-run        # plan only (the default)
npdb repair bids <dataset> --apply          # apply the safe planned repairs
npdb repair bids <dataset> --format json    # machine-readable result
npdb repair recover <dataset>               # roll back the latest incomplete operation
```

| Option (`repair bids`) | Effect |
|------------------------|--------|
| `--apply` | Write changes. Without it the command is read-only. |
| `--dry-run` | Explicit read-only plan (default). |
| `--format human\|json` | Output format. `json` returns the full result. |
| `--bids-version` | Version to supply when `BIDSVersion` is missing or invalid; `latest` allowed. |
| `--suffix-alias OLD=NEW` | Explicit suffix rename, repeatable. |
| `--bids-severity-threshold` | Final gate, as for conversion. |

## BIDS version

All repair and conversion commands accept `--bids-version latest`. This resolves the latest stable release from the [BIDS specification release API](https://api.github.com/repos/bids-standard/bids-specification/releases/latest) once per workflow and writes the concrete version (e.g. `1.11.2`, never `latest`) when `BIDSVersion` is missing, empty or of an invalid type.

- Existing valid version strings are preserved; this does not upgrade a dataset.
- Explicit numbers (`--bids-version 1.10.0`) need no network.
- Lookup failures are reported without guessing a fallback or modifying the dataset.

The manifest records the requested and resolved versions. Invalid `dataset_description.json` findings include JSON syntax status and field-level diagnostics (missing required fields, wrong common field types, JSON parse locations). Passing these basic checks does not override a validator error.

## Manifests, journals and recovery

Journaled application keeps metadata backups and recovery information **outside the dataset**:

```text
<dataset-parent>/.<dataset-name>.npdb-bids-repair/<operation-id>/
├── journal.json               # file changes, for recovery
└── validation_manifest.json   # original and final reports, operations, findings
```

- The manifest contains original and final validator reports, applied operations, resolved/unresolved findings with paths and explanations, counts, and the final severity-gate result. It is written before a final-severity failure is raised.
- Journals record file changes for recovery, not findings; read the manifest to diagnose remaining errors.
- A run with no changes still writes a manifest in a new operation directory, without a journal.
- Previous reports are kept. Report-writing failures stop the command.

## Examples

```bash
# Inspect, then apply; the CLI prints the manifest path to read remaining findings
npdb repair bids ./my-bids
npdb repair bids ./my-bids --apply --bids-version latest

# Rename a non-standard suffix everywhere (with associated files and IntendedFor)
npdb repair bids ./my-bids --apply --suffix-alias T2s=T2star

# Pipe the plan to another tool
npdb repair bids ./my-bids --format json > repair-plan.json

# An apply was interrupted (Ctrl+C, crash): restore the dataset
npdb repair recover ./my-bids
```
