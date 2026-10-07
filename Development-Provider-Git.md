# Provider: Git

[← Providers](Development-Providers)

Any git repository reachable over HTTP(S), or a local path, containing a BIDS dataset.

## Install

```bash
uv sync --active --extra git     # no Python package; exists so npdb[git] is a valid install
```

System tool: `git` on `PATH` (checked before every git command).

## Access

- Public repositories: nothing to do.
- Private HTTP repositories: export credentials (sent as a basic-auth header):

  ```bash
  export NP_GIT_USER=<user> NP_GIT_TOKEN=<token>
  ```

## Download

```bash
npdb convert bagel git <repository> <output> [conversion options]

npdb convert bagel git https://github.com/OpenNeuroDatasets/ds002799.git ./out
npdb convert bagel git https://github.com/OpenNeuroDatasets/ds002799/tree/<commit> ./out
npdb convert bagel git https://git.example.org/lab/private-bids.git ./out --mode auto
```

The repository is cloned with a sparse checkout of `/*` (everything) into `<output>/git_<owner>_<repo>`, then [unpacked and prepared](Development-Provider-Framework#preparation) and converted.

## Details

- A `/tree/<ref>` suffix pins a commit or branch: it is stripped from the clone URL, checked out, and appended to the dataset ID.
- The repository URL is recorded as `RepositoryURL`.
- `--cache-dir` is optional; metadata-only use does not need it.
