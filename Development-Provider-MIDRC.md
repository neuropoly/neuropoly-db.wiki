# Provider: MIDRC

Convert MIDRC Discovery datasets, file GUIDs, or a downloaded manifest.

## Prerequisites

- Complete [common setup](Development-Providers#common-setup)
- `dcm2niix` for DICOM conversion.

## Access

1. Sign in at <https://data.midrc.org/login>:
   - Complete registration.
   - Accept the Data Use Agreement.
2. Got to your **Profile**, create an API key and download `credentials.json`. Store it privately outside version control.
3. Add its path to your `.env` file (or export explicitly).

   ```bash
   NP_MIDRC_CREDENTIALS=/absolute/path/to/credentials.json
   ```

## Convert

1. Choose an input:
   - **Discovery**: copy the **dataset ID/URL** from the **Discovery page**.
   - **File**: copy **Object Id** from **Exploration > Data Files**.
   - **Cohort**: use **Download file manifest**.
2. Ensure enough space is available in the cache and output directories to:
   - Stage the data archives.
   - Extract the archives' content.
3. Run:

   ```bash
   npdb convert bagel midrc <input> ./out \
     --cache-dir "$HOME/.cache/npdb-downloads" --mode assist --headed
   ```

4. Review preparation reports, annotations, and JSON-LD. Resolve quarantined or
   unmapped imaging before publishing.
5. [Test and publish](Tutorial-4-NeuroData-to-Neurobagel#4-test).

## Reference

### Inputs and credentials

- Discovery input may be an ID such as `H6K0-A61V` or its endpoint URL.
- `records`/`files` `uid` are accepted.
- `guid`/`did` identifiers are accepted when they include the full `dg.MD1R/...` prefix; patient, study, and series IDs.
- Manifest are accepted, in the form of a JSON list:

  ```json
  [{"object_id": "dg.MD1R/00001e99-cdd5-43d1-871a-09b6f9df5dad"}]
  ```

- Duplicate GUIDs are deduplicated.
- Malformed or empty manifests will fail.

### Preparation

MIDRC maps structured case/study/series metadata in DICOM format. The conversion goes through the DICOM file structure with `dcm2niix` and unpacks everything to research file formats (e.g., NIfTI). The base `MIDRC` dataset is taken as `sourcedata`, all other associated sets create derivatives.

- Unknown acquisitions, unsupported annotations, and ambiguous conversions are reported or quarantined rather than inferred.
- `sourcedata/midrc/conversion_report.json` and `derivative_report.json` record mapped outputs and excluded sources.
- Source archives and intermediate files are not included in the produced dataset.
