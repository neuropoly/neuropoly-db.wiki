# Development: Neurobagel node management

Prerequisite: a running [development node](Development-Neurobagel-Deployment).
Run commands from the repository root.

## Reload datasets

1. Add or replace the `.jsonld` files in `seed-datasets/`.
2. Run the loader and wait for completion:

   ```bash
   docker compose restart init_data
   docker compose wait init_data
   docker compose logs --tail 50 init_data
   ```

   Confirm successful processing before continuing.
3. Restart dependent services:

   ```bash
   docker compose restart graph api federation query_federation proxy
   docker compose ps --all
   ```

4. Submit a query at <http://localhost:9000> and verify the updated datasets.

> [!IMPORTANT]
> **Reloading the node might take some time**:
>
> - The first queries might not show all datasets available.
> - Errors might appear because the vocabulary is still loading.
> - Some values in query fields might be missing.
>
> **In that case: wait, reload the page, and retry the query.**

## Add a modality term

1. Add the term to the `terms` array of the `nb` namespace in
   `config/neuropoly_imaging_modalities.json`.
2. Restart the API:

   ```bash
   docker compose restart api
   ```

3. Verify the new label in the query tool's **Imaging modality** filter.
4. Ask administrators to deploy accepted vocabulary changes to the public node.

## Reference

### Term fields

```json
{
  "name": "My new modality",
  "id": "MyNewModality",
  "abbreviation": "MNM",
  "data_type": "Imaging data"
}
```

| Field | Description | Constraints |
|-------|-------------|-------------|
| `name` | Human-readable label shown in the query tool. | Any string. |
| `id` | CamelCase local name of the `nb:` IRI (`nb:<id>`). | Must match `[a-zA-Z][a-zA-Z0-9_]+`. |
| `abbreviation` | BIDS suffix used in your dataset. | Must be unique across all terms. |
| `data_type` | Data type associated with the modality. | Any string. |

### Vocabulary implementation

| Usage | Description | Installation
|---------|-------------|-------------|
| Neurobagel API | Serves as usable query values | Mounted via Compose via `neuropoly_api_entrypoint.sh` and `inject_vocab_patch.py`. |
| npdb CLI | Uses terms for dataset ingestion | Read from `config/neuropoly_imaging_modalities.json`. |
