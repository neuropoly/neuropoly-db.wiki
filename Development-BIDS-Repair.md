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

## Inspect and apply

Applying repairs renames files and edits metadata. **Backup your data before running.**

1. Inspect the dataset without changing it:

   ```bash
   npdb repair bids ./my-bids --dry-run
   ```

2. Review the proposed operations. Some issues can be solved given different:
   - `--bids-version`: version of the BIDS schema to use for validation.
   - `--suffix-alias`: new BIDS compatible data suffixes replacing invalid ones.

3. When everything is reviewed, apply the plan:

   ```bash
   npdb repair bids ./my-bids --apply
   ```

4. Read the reported validation manifest for remaining findings. Resolve
   unsupported or ambiguous problems manually before conversion.

## Recover an interrupted apply

1. Restore the latest incomplete operation:

   ```bash
   npdb repair recover ./my-bids
   ```

2. Inspect the dataset again before retrying.

## Reference

### Supported repairs

- Unambiguous filename entities/order
- String-valued `Authors`,
- explicit missing `BIDSVersion`
- explicitly mapped suffixes with supported associated-file/path updates.

### Reports and recovery

Report directories are located beside the dataset:

```text
<dataset-parent>/.<dataset-name>.npdb-bids-repair/<operation-id>/
```

- `validation_manifest.json` contains original and final reports, operations, and unresolved findings.

- `journal.json` records mutations and backups for recovery.
