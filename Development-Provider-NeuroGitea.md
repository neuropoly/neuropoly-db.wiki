# Provider: NeuroGitea

[← Providers](Development-Providers)

NeuroPoly's data server (a Forgejo instance) at <https://data.neuro.polymtl.ca>. Source for `npdb convert bagel gitea` and the git/git-annex backend of `npdb download`.

```mermaid
sequenceDiagram
   actor User
   participant CLI as npdb command
   participant Env as .env / shell
   participant Forge as NeuroGitea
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
2. A NeuroGitea account, an SSH key registered on it, and a token with **Read** on organization, repository and user: [docs/get-access.md](https://github.com/neuropoly/neuropoly-db/blob/main/docs/get-access.md).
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
- **Testing:** coding agents and tests must never contact NeuroGitea. Tests mock `GiteaManagerFactory` and `load_dotenv` (see `test/test_download.py`).
