# Development: Neurobagel deployment

Deploy a development node to review JSON-LD or test npdb changes.
For production, use the
[Neurobagel production guide](https://neurobagel.org/user_guide/production_deployment).

Prerequisites: Docker Engine/Compose on Linux, or Docker Desktop on macOS/Windows,
with Compose support for `include` and `!override`.

## Deploy

1. Clone and initialize the recipes:

   ```bash
   git clone https://github.com/neuropoly/neuropoly-db.git
   cd neuropoly-db
   git submodule update --init --recursive -- neurobagel-recipes
   ```

2. Create `.env` from `template.env` if none exists:

   ```bash
   cp template.env .env
   ```

3. Set `NB_GRAPH_SECRETS_PATH` in `.env` to an absolute, private directory.
   Create `NB_GRAPH_ADMIN_PASSWORD.txt` and `NB_GRAPH_PASSWORD.txt` there,
   each containing a chosen password. Keep them outside version control.
4. Put your `.jsonld` files in `seed-datasets/`. If authorized to use the lab
   seeds instead:

   ```bash
   git submodule update --init --recursive -- seed-datasets
   ```

5. Check configuration, then start:

   ```bash
   docker compose config
   docker compose up -d
   ```

6. Check startup:

   ```bash
   docker compose ps --all
   docker compose logs --tail 50 init_data
   ```

   `init_data` should exit successfully; the other services should be running.
7. Open <http://localhost:9000>, submit a query, and check that your datasets appear.

Next: [Node management](Development-Neurobagel-Node-Management).

## Reference

### Ports and input directory

| Service | Host port variable | Default |
|---------|--------------------|---------|
| Query UI/proxy | `NB_PROXY_PORT_HOST` | 9000 |
| GraphDB | `NB_GRAPH_PORT_HOST` | 7200 |
| Node API | `NB_NAPI_PORT_HOST` | 8000 |
| Federation API | `NB_FAPI_PORT_HOST` | 8080 |


### Troubleshooting and shutdown

| Failure | Action |
|---------|--------|
| Port already allocated | Change the matching host port in `.env`, then redeploy. |
| No datasets | Check `seed-datasets/` and `init_data` logs. |
| Missing secrets | Check the absolute secrets directory and both password files. |
| Docker socket denied | Configure non-root Docker access on the host. |
