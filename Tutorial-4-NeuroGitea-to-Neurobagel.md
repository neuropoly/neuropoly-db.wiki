# Publish a NeuroGitea dataset on Neurobagel

This part is for **curators**: people who add or update datasets so others can find them in Neurobagel. You will take a BIDS dataset from NeuroGitea, clean its participant information, convert it to Neurobagel's format, test it on your own Neurobagel node, and submit it.

Details for every step are in the [Development](Development) pages linked below.

```mermaid
sequenceDiagram
  actor Curator
  participant Forge as NeuroGitea
  participant CLI as npdb
  participant Browser as Annotation tool
  participant Node as Local Neurobagel node
  participant Seeds as Seed datasets repository
  Curator->>Forge: Inspect dataset and participant table
  Curator->>CLI: repair bids --dry-run
  CLI-->>Curator: Proposed structural repairs
  Curator->>CLI: standardize bids
  CLI-->>Curator: Standardized participants files
  Curator->>Forge: Commit curated BIDS metadata
  Curator->>CLI: convert bagel gitea --mode assist
  CLI->>Forge: Clone dataset metadata
  CLI->>Browser: Annotate and ask for confirmation
  Browser-->>Curator: Confirm/review annotations
  CLI-->>Curator: JSON-LD output
  Curator->>Node: Load JSON-LD and verify query results
  Curator->>Seeds: Submit JSON-LD pull request
```

## Before you start

- [Development environment](Development-Environment-Setup), including the Rust BIDS validator and browser automation (`uv sync --active --dev --all-extras`, `uv run playwright install --with-deps chromium`).
- A NeuroGitea account with an SSH key and token, saved in `.env` ([Get access](https://github.com/neuropoly/neuropoly-db/blob/main/docs/get-access.md)):

  ```bash
  NP_GITEA_APP_URL=https://data.neuro.polymtl.ca
  NP_GITEA_APP_USER=<username>
  NP_GITEA_APP_TOKEN=<token>
  ```

- A [development Neurobagel node](Development-Neurobagel-Deployment) running on <http://localhost:9000>.

## 1. Look at the dataset

Clone the metadata (no imaging data needed) and check what the participants table looks like:

```bash
git clone git@data.neuro.polymtl.ca:datasets/<dataset>.git
cd <dataset>
head participants.tsv
cat dataset_description.json
```

Neurobagel needs at least a `participant_id` column, and benefits from `age`, `sex` and `diagnosis` columns, plus a `dataset_description.json` with a `Name`.

## 2. Check the BIDS structure

Preview the automatic structural repairs; nothing is written:

```bash
npdb repair bids . --dry-run
```

Read the plan. If repairs look right, they will be applied during conversion. More in [BIDS validation and repair](Development-BIDS-Repair).

## 3. Standardize the participants table

```bash
npdb standardize bids . --dry-run
npdb standardize bids .
git diff participants.tsv participants.json
```

If columns use lab-specific names, write a header map (`{"age": ["age_at_scan"]}`) and pass `--header-map`. More in [Participants standardization](Development-Standardization).

Commit the cleaned files back to NeuroGitea following the dataset's contribution rules (branch + pull request).

## 4. Convert to Neurobagel

Start in assisted mode: the browser opens the Neurobagel annotation tool and asks you to confirm each step.

```bash
cd ..
npdb convert bagel gitea <dataset> ./bagel-out --mode assist --headed
```

The command clones the dataset from NeuroGitea, repairs and validates it, annotates it, and writes JSON-LD files into `./bagel-out`. Annotation modes and imaging modality handling are explained in [Ingestion](Development-Ingestion).

## 5. Test on your node

```bash
cp ./bagel-out/*.jsonld /path/to/neuropoly-db/seed-datasets/
cd /path/to/neuropoly-db
docker compose restart init_data && sleep 5
docker compose restart graph api query_federation proxy
```

Open <http://localhost:9000>, click **Submit Query**, and check your dataset: number of subjects, ages, sexes, diagnoses, imaging modality labels.

## 6. Submit

Open a pull request adding the JSON-LD files to the [seed datasets repository](https://github.com/neuropoly/neurobagel-datasets), and ask the node administrators to redeploy <https://data.neuro.polymtl.ca/bagel>.

Next: [Part 5 - Curate external datasets with npdb](Tutorial-5-npdb-Automation)
