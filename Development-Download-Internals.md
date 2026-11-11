# Development: download internals

Operational steps are in
[Download data](https://github.com/neuropoly/neuropoly-db/blob/main/docs/download-data.md).
This page describes how the backend selects the right [provider](./Development-Providers.md) for each dataset.

## Important Neurobagel query result columns

| TSV column | Role |
|------------|------|
| `DatasetName` | Group rows and name the dataset output folder. |
| `SubjectID` | Identify the subject output/selection. |
| `AccessLink` | Direct HTTP(S) download URL. |
| `RepositoryURL` | Git source when the dataset has no direct download link. |
| `ImagingSessionPath` | Repository path used for sparse checkout. |

## Download data location

- Data is stored under the dataset folder named by `DatasetName`.
- Each imaging file's subpath is reconstructed as `SubjectID/ImagingSessionPath`.

## Backend selection

Selection is per dataset (row) identified by `DatasetName`. The provider selection uses, in order:

| Priority | Query field | Backend | Usage |
|----------|-------------|----------|-------|
| 1 | `AccessLink` | HTTP(S) | HTTP(S) fetches in parallel |
| 2 | `RepositoryURL` | git | Sparse git checkout of selected `SubjectID` and `ImagingSessionPath` |
| 3 | `RepositoryURL` | git-annex | Executes `(2)`, then run `git-annex` on the content |
