# Development: Neurobagel node management

[← Development](Development)

Day-to-day operations on a development Neurobagel node deployed with [Neurobagel deployment](Development-Neurobagel-Deployment). All commands run from the repository root.

```mermaid
sequenceDiagram
  actor Curator
  participant Files as JSON-LD / modality config
  participant Compose as Docker Compose
  participant Init as init_data
  participant Graph as GraphDB
  participant API as Neurobagel API
  participant Query as Query UI
  Curator->>Files: Add dataset or vocabulary term
  alt Dataset changed
    Curator->>Compose: Restart init_data
    Compose->>Init: Load JSON-LD files
    Init->>Graph: Refresh graph data
    Curator->>Compose: Restart graph, API, query federation, proxy
  else Vocabulary changed
    Curator->>Compose: Restart API
    API->>Files: Read custom modality vocabulary
    API-->>Query: Serve merged modality labels
  end
  Curator->>Query: Submit query and verify update
```

- [Update the datasets](#update-the-datasets)
- [Hot-reloading](#hot-reloading)
- [NeuroPoly vocabulary extensions](#neuropoly-vocabulary-extensions)
- [Custom imaging modality vocabulary](#custom-imaging-modality-vocabulary)

## Update the datasets

Place new `.jsonld` files in `./seed-datasets`, **or in the directory set by `LOCAL_GRAPH_DATA` in `.env`**. Then restart the node:

```bash
docker compose restart
```

## Hot-reloading

Reload datasets without stopping the whole node:

```bash
docker compose restart init_data
echo "Waiting for init_data to complete..." && sleep 5
docker compose restart graph api query_federation proxy
echo "Waiting for graph and api services to restart..." && sleep 20
```

Check the result:

```bash
docker compose logs --tail 50 init_data
docker compose ps
```

## NeuroPoly vocabulary extensions

The stock Neurobagel API only knows the 8 standard BIDS imaging modalities. This deployment extends it to also display human-readable labels for the **13 NeuroPoly-specific terms** (microscopy, tomography, `T2star`, ...) stored in `config/neuropoly_imaging_modalities.json`.

This happens at container start-up through three files mounted into the `api` service:

| Mounted file | Container path | Purpose |
|---|---|---|
| `scripts/neuropoly_api_entrypoint.sh` | `/usr/src/api_entrypoint.sh` | Replaces the stock entrypoint; runs the vocabulary patch, then starts uvicorn. |
| `scripts/inject_vocab_patch.py` | `/usr/src/neurobagel/inject_vocab_patch.py` | Writes a `sitecustomize.py` snippet that merges custom terms with the standard vocabulary on every `/imaging_modalities` request. |
| `config/neuropoly_imaging_modalities.json` | `/usr/src/neurobagel/neuropoly_imaging_modalities.json` | The NeuroPoly vocabulary, read by both the patch and the CLI. |

> [!NOTE]
> `neurobagel-recipes/` is never modified. The root `docker-compose.yml` uses a Docker Compose `!override` tag on the `api` service volumes to inject these files.

After editing the vocabulary, restart the API:

```bash
docker compose restart api
```

Then open the query tool and check that the new labels appear in the **Imaging modality** filter.

## Custom imaging modality vocabulary

`config/neuropoly_imaging_modalities.json` is the **single source of truth** for NeuroPoly's custom imaging modality terms. It drives two things:

1. **CLI ingestion** (`npdb convert bagel ... --extend-modalities`, the default): resolves BIDS suffixes to `nb:` IRIs before calling `bagel`. See [Ingestion](Development-Ingestion#extending-imaging-modality-support).
2. **Query tool labels**: the API container reads this file at start-up and injects the human-readable names into the `/imaging_modalities` vocabulary endpoint.

### Adding a new term

Add an entry to the `terms` array of the `nb` namespace block:

```json
{
  "namespace_prefix": "nb",
  "namespace_url": "http://neurobagel.org/vocab/",
  "vocabulary_name": "NeuroPoly extended imaging modality terms",
  "version": "1.0.0",
  "terms": [
    ...
    { "name": "My new modality", "id": "MyNewModality", "abbreviation": "MNM", "data_type": "Modality's data type" }
  ]
}
```

| Field | Description | Constraints |
|-------|-------------|-------------|
| `name` | Human-readable label shown in the query tool. | Any string. |
| `id` | CamelCase local name of the `nb:` IRI (`nb:<id>`). | Must match `[a-zA-Z][a-zA-Z0-9_]+`. |
| `abbreviation` | BIDS suffix used in your dataset. | Must be unique across all terms. |
| `data_type` | Data type associated with the modality. | Any string. |

Then [restart the API](#neuropoly-vocabulary-extensions) or [hot-reload](#hot-reloading) the node to see the term in the query tool.

> [!IMPORTANT]
> The public node at <https://data.neuro.polymtl.ca/bagel> uses the vocabulary deployed on the server. Vocabulary changes merged in this repository must also be deployed there by its administrators.
