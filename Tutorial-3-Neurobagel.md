# Find and download data with Neurobagel

[Neurobagel](https://neurobagel.org) is a search engine for the lab's datasets. Instead of opening each dataset, you ask a question ("females with a T2-weighted scan") and get every matching subject, across all datasets.

NeuroPoly's Neurobagel lives at **<https://data.neuro.polymtl.ca/bagel>** (VPN + [neuropoly GitHub organization](https://github.com/neuropoly) membership).

```mermaid
sequenceDiagram
	actor User
	participant Query as Neurobagel query tool
	participant Node as NeuroPoly Neurobagel node
	participant TSV as Results TSV
	participant CLI as npdb download
	participant Store as NeuroGitea / HTTP source
	User->>Query: Set filters and submit query
	Query->>Node: Find matching datasets and subjects
	Node-->>Query: Dataset cards and match counts
	User->>Query: Select datasets and export
	Query-->>TSV: One row per matching subject/session
	User->>CLI: npdb download results.tsv
	CLI->>Store: Fetch selected data paths
	Store-->>CLI: Imaging files
	CLI-->>User: Local cohort folders
```

This part of the tutorial is maintained in the repository's user guide, so it stays in sync with `npdb`:

1. [Get access](https://github.com/neuropoly/neuropoly-db/blob/main/docs/get-access.md): VPN, GitHub organization, NeuroGitea SSH key and token.
2. [Install npdb](https://github.com/neuropoly/neuropoly-db/blob/main/docs/install.md).
3. [Find data](https://github.com/neuropoly/neuropoly-db/blob/main/docs/find-data.md) in the query tool and export the results.
4. [Download data](https://github.com/neuropoly/neuropoly-db/blob/main/docs/download-data.md) with `npdb download`.

Then follow the end-to-end example: **[Tutorial: your first cohort](https://github.com/neuropoly/neuropoly-db/blob/main/docs/tutorial-first-cohort.md)**.

## Exercise

1. Find all datasets with **DWI** images.
2. Narrow down to subjects **older than 50**.
3. Export only one dataset and download it with `npdb download --no-verify-ssl results.tsv -o ./exercise`.
4. Compare what you downloaded with the same dataset on NeuroGitea ([Part 2](Tutorial-2-NeuroGitea)): which files did sparse checkout skip?

Next: [Part 4 - Publish a NeuroGitea dataset on Neurobagel](Tutorial-4-NeuroGitea-to-Neurobagel)
