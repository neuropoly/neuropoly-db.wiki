# Data management platform at a glance

NeuroPoly data lives in a few places. Each one has a job.

```mermaid
flowchart LR
    SCAN[Scanners and<br/>questionnaires] --> DUKE[Duke<br/>raw data and projects]
    DUKE -- curation, BIDS --> NG[NeuroGitea<br/>organized BIDS datasets]
    NG -- npdb convert --> NB[Neurobagel<br/>searchable catalogue]
    NB -- query results TSV --> YOU[You]
    YOU -- npdb download --> NG
```

| Place | What it is | Who uses it | Learn more |
|-------|-----------|-------------|------------|
| **Duke** | Lab storage: raw scanner data (DICOM) and project folders. Little standardization. | Everyone with a lab account | [Tutorial 1](Tutorial-1-Duke) |
| **NeuroGitea** (<https://data.neuro.polymtl.ca>) | Lab data server (Forgejo). Organized BIDS datasets, versioned with git and git-annex. | Everyone, read access; curators write | [Tutorial 2](Tutorial-2-NeuroGitea) |
| **Neurobagel** (<https://data.neuro.polymtl.ca/bagel>) | Search engine over the datasets: filter subjects by age, sex, diagnosis, imaging modality... | Everyone | [Tutorial 3](Tutorial-3-Neurobagel) |
| **`npdb`** | Command line tool. Downloads your Neurobagel selection; curators also use it to prepare and publish datasets. | Everyone (download), curators (the rest) | [User guide](https://github.com/neuropoly/neuropoly-db#readme), [Tutorials 4-5](Tutorial-4-NeuroGitea-to-Neurobagel) |

## What you need

- The Polytechnique **VPN** when outside the campus network.
- Membership in the **[neuropoly GitHub organization](https://github.com/neuropoly)** for Neurobagel.
- A **NeuroGitea account** with an SSH key and a token to download data.

All three are covered in [Get access](https://github.com/neuropoly/neuropoly-db/blob/main/docs/get-access.md).
