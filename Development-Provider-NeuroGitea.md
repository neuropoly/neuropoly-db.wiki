# Provider: NeuroData

[← Providers](Development-Providers)

NeuroPoly's data server (a Forgejo instance) at <https://data.neuro.polymtl.ca>. Source for `npdb convert bagel gitea` and the git/git-annex backend of `npdb download`.

```mermaid
sequenceDiagram
   actor User
   participant CLI as npdb command
   participant Env as .env / shell
   participant Forge as NeuroData
   participant Git as git / git-annex
   participant Pipeline as Conversion or download
   User->>CLI: dataset name or query-results TSV
   CLI->>Env: Load URL, username, token
   CLI->>Forge: Authenticate and resolve repository
   alt convert bagel gitea
      CLI->>Git: Shallow, metadata-only clone
      Git-->>Pipeline: Dataset for shared conversion
   else npdb download
      CLI->>Git: Sparse checkout selected sessions
      opt git-annex branch exists
         CLI->>Git: Retrieve selected annexed files
      end
      Git-->>Pipeline: Downloaded files
   end
   Pipeline-->>User: JSON-LD or files + summary
```

## Install

```bash
uv sync --active --extra gitea         # py-gitea; `download` is an alias
```

System tools: `git` and `git-annex` on `PATH`.

## Access

1. VPN when off campus.
2. A NeuroData account, an SSH key registered on it, and a token with **Read** on organization, repository and user: [docs/get-access.md](https://github.com/neuropoly/neuropoly-db/blob/main/docs/get-access.md).
3. Credentials in `.env` (loaded automatically from the current folder, then the repository root) or the environment:

   ```bash
   NP_GITEA_APP_URL=https://data.neuro.polymtl.ca
   NP_GITEA_APP_USER=<username>
   NP_GITEA_APP_TOKEN=<token>
   ```

   Missing values fail with `Missing required environment variables: ...`.

## Download

Convert a dataset (`<dataset>` is the repository name under the `datasets` organization):

```bash
npdb convert bagel gitea <dataset> <output> --no-verify-ssl [conversion options]
npdb convert bagel gitea whole-spine ./out --no-verify-ssl --mode assist --headed
```

The repository is cloned light (no annexed content), its URL and access type are read from the repository, and the [local pipeline](Development-Ingestion) runs.

Download a Neurobagel query selection:

```bash
npdb download --no-verify-ssl results.tsv -o ./my-cohort
```

Sparse checkout of the selected sessions, then `git-annex` retrieval when the repository has a `git-annex` branch. See [Download internals](Development-Download-Internals).

## Details

- **SSL:** `--no-verify-ssl` is currently required; the server's certificate chain is not trusted by default clients. The VPN mitigates the risk. `NP_GITEA_APP_VERIFY_SSL` in `template.env` is **not** read; only the flag counts.
- **Authentication:** git over HTTPS uses `http.extraHeader=Authorization: Basic <user:token>`. Prompts are disabled (`GIT_TERMINAL_PROMPT=0`, askpass neutralized) so runs never hang. SSH, when used, runs with `StrictHostKeyChecking=accept-new` and `BatchMode=yes`.
- **Latency benchmark:** `scripts/benchmark_neurodata.sh` times every call class npdb makes to the server: network (DNS, TCP, TLS, TTFB, SSH handshake), REST (`/api/v1` org and paginated repo listing), HTTPS git (`ls-remote`, shallow blobless clone, sparse checkout, `git-annex` branch fetch), SSH git-annex (`init`, `merge`, `get` of one small file) and npdb's own `GiteaProviderFactory` init. Each run picks a random dataset from the list to avoid caching, and each call is bounded by a timeout and never retried. It writes `samples.tsv`, `summary.tsv` and `report.md` (min/median/p90/max per call, mapped to npdb call sites).

  ```bash
  scripts/benchmark_neurodata.sh --no-verify-ssl -n 10 -t 30 -d "whole-spine,other-ds"
  scripts/benchmark_neurodata.sh --dry-run          # print commands only
  scripts/benchmark_neurodata.sh -g net,api -n 20   # subset of groups
  ```

  Run it manually; it contacts the server.

  Timed-out calls remain marked `TIMEOUT` and use the configured timeout as their duration (a lower bound, not a completion time). They contribute to summary and per-dataset statistics, including when every call times out. Other failures and skipped calls are excluded from duration statistics.

  A preflight `GET /api/v1/user` checks TLS and the token before any timing. Every failure is classified (`AUTH`, `TLS`, `NOT_FOUND`, `SERVER_ERROR`, `DNS`, `CONNECT`, `TIMEOUT`, `OTHER`) and printed with a hint and the tail of its log. `AUTH` (HTTP 401/403, rejected SSH key) and `TLS` failures stop the benchmark at once so the call is not repeated: it writes a partial report and exits with code 3 (AUTH) or 4 (TLS). Use `-v` to print each command (secrets redacted) and HTTP codes, and `-vv` to also trace curl/git/ssh traffic. `NP_GITEA_APP_VERIFY_SSL` is ignored here too; pass `--no-verify-ssl`. If you have no SSH key for the server, skip the SSH-based groups with `-g net,api,git,npdb`.
- **Testing:** coding agents and tests must never contact NeuroData. Tests mock `GiteaProviderFactory` and `load_dotenv` (see `test/test_download.py`).
