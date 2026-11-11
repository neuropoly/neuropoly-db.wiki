# Access organized data on NeuroData

Use this procedure to inspect or retrieve a whole repository manually.
For selected cohorts, use [Neurobagel](Tutorial-3-Neurobagel).

Prerequisites: `git`, `git-annex`, VPN when off campus, and a registered
[NeuroData account and SSH key](https://github.com/neuropoly/neuropoly-db/blob/main/docs/get-access.md).

## Steps

1. Log in at <https://data.neuro.polymtl.ca> and open the `datasets` organization.
2. Select a dataset and copy its **Clone** URL.
3. Clone the metadata:

   ```bash
   git clone <repository_url>
   cd <dataset>
   ```

4. Inspect `dataset_description.json`, `participants.tsv`, and a subject/session
   folder.
5. Retrieve imaging content when needed:

   ```bash
   git annex init
   git annex get
   ```

   This retrieves all annexed content. Allow enough disk space.
6. Check that imaging files contain data rather than unfetched annex references.

## Reference

Git stores lightweight metadata and references; git-annex retrieves the imaging
content. To retrieve only a specific path, use `git annex get <path>`.

Next: [Find and download data with Neurobagel](Tutorial-3-Neurobagel).
