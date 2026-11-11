# Publish a NeuroData dataset on Neurobagel

For curators adding or updating catalogue metadata.

Prerequisites: a [development environment](Development-Environment-Setup),
[NeuroData access](https://github.com/neuropoly/neuropoly-db/blob/main/docs/get-access.md),
and a [development node](Development-Neurobagel-Deployment).

## 1. Inspect the dataset

```bash
git clone git@data.neuro.polymtl.ca:datasets/<dataset>.git
cd <dataset>
head participants.tsv
cat dataset_description.json
npdb repair bids . --dry-run
```

Check participant IDs, available age/sex/diagnosis data, and the repair plan.
Keep a copy before applying changes; standardization and conversion can edit metadata.

## 2. Standardize participants

```bash
npdb standardize bids . --dry-run
npdb standardize bids .
git diff participants.tsv participants.json
```

Review the changes and submit the cleaned metadata through the dataset's
branch/pull-request process before converting the remote dataset.
For custom column names, use a
[header map](Development-Standardization#header-map).

## 3. Convert

From a folder with your NeuroData `.env`, run:

```bash
npdb convert bagel gitea <dataset> ./bagel-out --mode assist --headed
```

Review the annotation in the browser and the generated JSON-LD and provenance.
If the lab endpoint requires the certificate workaround, see
[NeuroData SSL reference](Development-Provider-NeuroData#ssl).

## 4. Test

1. Copy the generated `.jsonld` files into your development node's `seed-datasets/`.
2. Follow [Reload datasets](Development-Neurobagel-Node-Management#reload-datasets).
3. Submit a query at <http://localhost:9000> and check subject counts,
   ages, sexes, diagnoses, and imaging labels.

## 5. Submit

Open a pull request with the JSON-LD files in the
[seed datasets repository](https://github.com/neuropoly/neurobagel-datasets).
Ask node administrators to deploy the accepted changes.

## Reference

The participant table needs `participant_id`; useful descriptors include age,
sex, and diagnosis. Dataset metadata needs a name and an access/landing URL.
For local datasets or annotation-mode choices, use
[Ingestion](Development-Ingestion).

Next: [Curate external datasets](Tutorial-5-npdb-Automation).
