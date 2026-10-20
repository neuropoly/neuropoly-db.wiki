# Development: Neurobagel deployment

[← Development](Development)

> [!NOTE]
> **Users do not need this page.** NeuroPoly runs a Neurobagel node for everyone at <https://data.neuro.polymtl.ca/bagel> (VPN + membership in the [neuropoly GitHub organization](https://github.com/neuropoly)). Deploy your own node only to develop or test `npdb`, the NeuroPoly vocabulary extensions, or new JSON-LD files before publishing them.

Neurobagel maintains a [recipe repository](https://github.com/neurobagel/recipes) of Docker Compose recipes for local and remote, development and production nodes. This repository includes those recipes as the `neurobagel-recipes` submodule and extends them (root `docker-compose.yml`) to ease development deployment and add the NeuroPoly imaging modality vocabulary (see [Neurobagel node management](Development-Neurobagel-Node-Management#neuropoly-vocabulary-extensions)).

For a **production** deployment, follow the [Neurobagel production documentation](https://neurobagel.org/user_guide/production_deployment) instead.

```mermaid
flowchart LR
   JSONLD[LOCAL_GRAPH_DATA/*.jsonld] --> INIT[init_data]
   INIT --> GRAPH[GraphDB]
   BROWSER[Browser] --> PROXY[Development proxy]
   PROXY --> QUERY[Query UI]
   QUERY --> API[Node API]
   QUERY --> FAPI[Federation API]
   API --> GRAPH
   FAPI --> GRAPH
   CONFIG[.env and Compose config] --> SERVICES[Docker Compose services]
   SERVICES --> INIT
   SERVICES --> GRAPH
   SERVICES --> PROXY
```

- [Prerequisites](#prerequisites)
- [Deploy a development node](#deploy-a-development-node)
- [Ports](#ports)
- [Datasets served by the node](#datasets-served-by-the-node)
- [Troubleshooting](#troubleshooting)

## Prerequisites

### Linux

| | |
|-|-|
| **Docker engine** | &geq; v29.1.4 |
| **Docker Compose** | &geq; v5.0.0 |

Follow the [Docker engine installation steps](https://docs.docker.com/engine/install/ubuntu/). **Make sure you can [use docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)**.

> [!WARNING]
> Docker Desktop is available on Linux, but performance and stability are better with the Docker engine. If you use Docker Desktop, install the latest version.

### Windows and macOS

| | |
|-|-|
| **Docker Desktop** | &geq; v4.56.0 |

Install [Docker Desktop](https://docs.docker.com/get-started/get-docker/).

> [!CAUTION]
> On macOS and Windows, Docker commands should not need `sudo`. Prefixing the commands below with `sudo` is safe in this context, but you should reinstall Docker Desktop from scratch to avoid security issues. If the problem persists, ask on the [Docker forums](https://forums.docker.com).

## Deploy a development node

1. Clone the repository and its submodules:

   ```bash
   git clone https://github.com/neuropoly/neuropoly-db.git
   cd neuropoly-db
   git submodule update --init --recursive
   ```

   The last command fails without access to the private [seed datasets repository](https://github.com/neuropoly/neurobagel-datasets). Use this instead:

   ```bash
   git submodule update --init --recursive neurobagel-recipes
   ```

2. Create the environment file:

   ```bash
   cp template.env .env
   ```

   Change ports in `.env` if some are already used on your machine (see [Ports](#ports)).

3. <a name="docker-compose-up"></a>Start the node:

   ```bash
   docker compose up -d
   ```

   ![docker compose up](images/dev/docker_compose_up.png)

   Warnings about unset variables (`NB_NAPI_BASE_PATH`, `NB_QUERY_CLIENT_ID`, `NB_FAPI_BASE_PATH`, `NB_QUERY_HEADER_SCRIPT`) are expected for a development node. The orphan container warning only appears if you used the dev container with the same project name and can be ignored.

4. Check that all containers are running:

   ```bash
   docker compose ps
   ```

   ![docker compose ps](images/dev/docker_compose_ps.png)

   `init_data` exits once it has loaded the datasets; this is normal.

5. Open the query tool at <http://localhost:9000> (or the port set in `NB_QUERY_PORT_HOST`) and click **Submit Query**.

   ![Neurobagel query tool on localhost](images/dev/neurobagel_localhost_9000.png)

6. Stop the node when done:

   ```bash
   docker compose down
   ```

## Ports

| Service | Port variable | Default port |
|---------|---------------|--------------|
| Neurobagel query tool (through the proxy) | `NB_QUERY_PORT_HOST` | 9000 |
| GraphDB | `NB_GRAPH_PORT_HOST` | 7200 |
| Node API | `NB_NAPI_PORT_HOST` | 8000 |
| Federation API | `NB_FAPI_PORT_HOST` | 8080 |

`NB_API_QUERY_URL=/` works locally because the development proxy routes API paths to the federation container.

Check the effective configuration after editing `.env`:

```bash
docker compose config
```

## Datasets served by the node

The node ingests every `.jsonld` file under `LOCAL_GRAPH_DATA` (default `./seed-datasets`):

- With access, sync the seed datasets:

  ```bash
  git submodule update --init --recursive seed-datasets
  ```

- Add your own JSON-LD files there (for example, the output of `npdb convert bagel`, see [Ingestion](Development-Ingestion)), then [restart](#docker-compose-up) or [hot-reload](Development-Neurobagel-Node-Management#hot-reloading) the node.
- To serve another folder, set `LOCAL_GRAPH_DATA` in `.env` and redeploy.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `port is already allocated` | Change the matching `*_PORT_HOST` variable in `.env`, then `docker compose up -d`. |
| Query tool shows no datasets | Check that `LOCAL_GRAPH_DATA` contains `.jsonld` files, then run `docker compose logs init_data`. |
| New vocabulary labels missing | Restart the API: `docker compose restart api` (see [Node management](Development-Neurobagel-Node-Management)). |
| `permission denied` on the Docker socket (Linux) | Follow the non-root Docker post-install steps above, then log out and in again. |
