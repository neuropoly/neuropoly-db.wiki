# Access and organize data on Duke

Prerequisite: a lab account with access to
[Duke storage](https://intranet.neuro.polymtl.ca/data/duke.html).

## Steps

1. Open Duke using the access method in the storage guide.
2. Locate the acquisition under `mri/` or your research folder under `projects/`.
3. For raw DICOM data, convert and review the images before organizing them as BIDS.
4. Keep analysis scripts, processed data, and results in the project's agreed layout.

## Storage reference

- `mri/`: raw scanner data and questionnaires; acquisition layouts vary by site.
- `projects/`: research-team-managed data, scripts, and results.
- DICOM-to-NIfTI conversion tools include `dcm2niix` and HeuDiConv. Conversion
  alone does not establish BIDS compliance.

Next: [Access organized data on NeuroData](Tutorial-2-NeuroData).
