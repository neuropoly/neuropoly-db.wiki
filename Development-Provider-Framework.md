# Development: provider framework

[← Development](Development) · [Providers](Development-Providers)

Infrastructure shared by every `npdb convert bagel <provider>` command: how a provider manager is built, what happens to downloaded files before conversion, the cache rule, credential loading, and how to add a provider. Per-provider usage lives in [Providers](Development-Providers).

- [Flow](#flow)
- [Code map](#code-map)
- [Unpacking](#unpacking)
- [Preparation](#preparation)
- [Shared cache rule](#shared-cache-rule)
- [Credentials and environment](#credentials-and-environment)
- [Adding a provider](#adding-a-provider)

## Flow

```text
CLI command -> _provider_call -> ProviderManagerFactory.create(provider)
  -> manager.fetch(identifier, <output>/<provider>_<dataset_id>)
       -> download -> manager.unpack -> manager.prepare  (= prepare_fetched)
  -> local2bagel(prepared dataset)  (validation + repair, annotation, JSON-LD)
```

- The fetch directory is `<output>/<provider>_<dataset_id>`; `dataset_id` is derived from the identifier (`/` and `.` replaced by `_`; git and MIDRC compute their own).
- `fetch` returns the **prepared** dataset path. The CLI no longer unpacks or prepares.
- Providers that collect several components (Figshare collection articles, MIDRC jobs, Mendeley files) accumulate them into **one** dataset root and prepare it **once**, after the whole loop.
- MIDRC and Mendeley downloads show a live progress display (download observers).
- After fetch, the pipeline is identical to [`npdb convert bagel local`](Development-Ingestion).

## Code map

| Path | Role |
|------|------|
| `src/npdb/managers/model.py` | `ProviderName` enum, `ProviderManager` base (`fetch`, `unpack`, `prepare`, `prepare_fetched`, `describe`, `ensure_cache_dir`), `GitManager` (sparse clone, auth headers). |
| `src/npdb/managers/preparation.py` | `unpack_provider_archives`, `extract_archive`, `prepare_provider_dataset`. |
| `src/npdb/managers/<provider>.py` | One manager per provider. |
| `src/npdb/factories.py` | `ProviderManagerFactory.create` (reads credentials from the environment), `GiteaManagerFactory`. |
| `src/npdb/cli/cli.py` | One `@bagel.command` per provider, all calling `_provider_call`. |

## Unpacking

`ProviderManager.unpack` scans the download for ZIP and TAR archives (including gzip, bzip2 and xz compressed TAR):

- Each archive is extracted into the directory containing it and deleted **only after** successful extraction.
- Member paths are validated; unsafe paths fail extraction.
- Ordinary files are unchanged.
- Archives found inside newly extracted content are **not** recursively unpacked.

## Preparation

`ProviderManager.prepare` normalizes common layouts into a BIDS root:

1. If no `derivatives/` exists, non-hidden top-level directories other than `rawdata`, `sub-*`, `sourcedata`, `stimuli`, `code` and `phenotype` are moved into a new `derivatives/`.
2. The contents of `rawdata/` are moved to the dataset root and the empty `rawdata/` is removed.
3. If `participants.tsv` is missing, it is generated with `participant_id`, `age` and `sex`, from the unique `sub-<label>` entities in raw-data file and directory names. Age and sex are `N/A`. Existing tables are preserved.

Providers can override `unpack`/`prepare` (Mendeley selects a single wrapped dataset root; MIDRC converts DICOMs and builds derivatives, see [MIDRC](Development-Provider-MIDRC#preparation)).

## Shared cache rule

Providers that download large archives or bundles use a persistent local cache:

- `--cache-dir` on the CLI, otherwise `NP_NPDB_CACHE_DIR`.
- A manager with `requires_cache = True` (Kaggle), or one that calls `ensure_cache_dir(required=True)` (MIDRC Discovery), fails with: *A cache directory is required for this provider. Pass --cache-dir or set NP_NPDB_CACHE_DIR.*
- This avoids silently downloading very large archives into a temporary directory that may be cleaned up, or that fills the system disk.

```bash
export NP_NPDB_CACHE_DIR="$HOME/.cache/npdb-downloads"
```

## Credentials and environment

`ProviderManagerFactory.create` reads provider credentials from **process environment variables** (`NP_GIT_*`, `NP_MENDELEY_ACCESS_TOKEN`, `NP_MIDRC_*`, `NP_ZENODO_TOKEN`, `NP_FIGSHARE_TOKEN`); CLI options (`--token`, `--credentials-path`, `--endpoint`) take precedence.

> [!IMPORTANT]
> `.env` is loaded automatically only by `npdb download` and `npdb convert bagel gitea`. For the other providers, export it first:
>
> ```bash
> set -a; source .env; set +a
> ```

Variable template: [template.env](https://github.com/neuropoly/neuropoly-db/blob/main/template.env).

## Adding a provider

1. Add a member to `ProviderName` in `src/npdb/managers/model.py`.
2. Create `src/npdb/managers/<provider>.py` with a `ProviderManager` subclass:
   - set `provider_name`, and `requires_cache = True` if downloads are always large,
   - implement `fetch(identifier, output_dir, **kwargs) -> Path` that downloads into `output_dir` and returns `self.prepare_fetched(output_dir)`,
   - get the provider's client library inside `fetch` with `require_module("<module>", extra="<provider>", feature="The <Name> provider")` from `npdb.extras` (never import it at module level), and system tools with `require_executable`,
   - override `describe`, `unpack` or `prepare` only if the defaults do not fit.
3. Add a branch to `ProviderManagerFactory.create` reading `NP_<PROVIDER>_*` variables.
4. Add a `@bagel.command("<provider>")` in `src/npdb/cli/cli.py` that calls `_provider_call`. Document access requirements in its docstring.
5. Add an optional-dependency extra named after the provider in `pyproject.toml` (an empty list if it needs no package) and include it in `all`; run `uv lock`.
6. Add the variables to `template.env`.
7. Add offline tests (mock the client library; see `test/test_figshare.py`, `test/test_provider_archives.py`, `test/test_provider_dataset.py`), and the missing-extra case to `test/test_extras.py`.
8. Add a page `Development-Provider-<Name>` and list it in [Providers](Development-Providers), [Development](Development) and `_Sidebar`.
