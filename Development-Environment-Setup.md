# Development: environment setup

[← Development](Development)

This page sets up a full development environment: every optional dependency, browser automation, native validation and conversion tools, and the test suite.

```mermaid
flowchart TD
   START[Clone repository] --> CHOICE{Choose setup}
   CHOICE -- VS Code --> CONTAINER[Dev container]
   CHOICE -- local --> VENV[Python + uv environment]
   CONTAINER --> EXTRAS[Provider extras + dev tools]
   VENV --> EXTRAS
   EXTRAS --> BROWSER[Playwright + Chromium]
   EXTRAS --> NATIVE[Native tools: git, validator, dcm2niix]
   BROWSER --> TEST[Offline test suite]
   NATIVE --> TEST
```

- [Option A: VS Code dev container (recommended)](#option-a-vs-code-dev-container-recommended)
- [Option B: local installation](#option-b-local-installation)
- [Dependency extras and groups](#dependency-extras-and-groups)
- [Native tools](#native-tools)
- [Environment variables](#environment-variables)
- [Running the tests](#running-the-tests)

## Option A: VS Code dev container (recommended)

1. Install Docker (see [Neurobagel deployment](Development-Neurobagel-Deployment#prerequisites) for versions) and VS Code with the **Dev Containers** extension.
2. Clone the repository with its submodules:

   ```bash
   git clone https://github.com/neuropoly/neuropoly-db.git
   cd neuropoly-db
   git submodule update --init --recursive
   ```

   Without access to the private [seed datasets repository](https://github.com/neuropoly/neurobagel-datasets), initialize only the public recipes and validator:

   ```bash
   git submodule update --init --recursive -- neurobagel-recipes tools/bids-validator-rust
   ```

3. Open the folder in VS Code and run **Dev Containers: Reopen in Container**.

The container ([.devcontainer/Dockerfile](https://github.com/neuropoly/neuropoly-db/blob/main/.devcontainer/Dockerfile)) builds the Rust BIDS validator with Rust 1.90.0 and installs `dcm2niix`. On creation, [.devcontainer/postCreate.sh](https://github.com/neuropoly/neuropoly-db/blob/main/.devcontainer/postCreate.sh):

- creates `.venv` and runs `uv sync --active --dev --all-extras` (re-run automatically when `pyproject.toml` or `uv.lock` change),
- installs Playwright Chromium with its system dependencies,
- registers a `Python (neuropoly-db)` Jupyter kernel,
- links the native validator into `.venv/bin`.

> [!NOTE]
> The Docker daemon runs outside the dev container. Paths inside `/workspaces/...` are not valid host bind-mount paths. For smoke tests in other containers, `docker cp` files in instead of mounting them.

## Option B: local installation

Prerequisites: [Python 3.12+](https://www.python.org/downloads/), [uv](https://docs.astral.sh/uv/getting-started/installation/), [Rust 1.90+ with Cargo](https://rustup.rs/), `git`, `git-annex`. Rust is for source development; binary wheels already contain the validator.

```bash
git clone https://github.com/neuropoly/neuropoly-db.git
cd neuropoly-db
git submodule update --init --recursive -- neurobagel-recipes tools/bids-validator-rust

uv venv .venv
source .venv/bin/activate
uv sync --active --dev --all-extras

# Browser automation for --mode assist|auto|full-auto
uv run playwright install --with-deps chromium
```

If `uv venv` asks whether to replace an existing `.venv`, answer `yes`. If it still fails, delete the content of `.venv` and run it again.

Then install the [native tools](#native-tools).

## Dependency extras and groups

Every provider backend has its own **extra**; development tools are a **dependency group**. The core install has no provider libraries and every command still loads: a provider whose extra is missing stops with `... requires the '<extra>' extra. Install it with: pip install 'npdb[<extra>]'`. Missing system tools (`git`, `git-annex`, `dcm2niix`) and missing/damaged native validator bundles are reported explicitly.

| Extra | Python packages | Used by |
|-------|-----------------|---------|
| `gitea` | `py-gitea` | `npdb download`, `convert bagel gitea` |
| `git` | none (system `git`) | `convert bagel git` |
| `kaggle` | `kagglehub` | `convert bagel kaggle` |
| `mendeley` | none (core `httpx`) | `convert bagel mendeley` |
| `figshare` | none (core `httpx`) | `convert bagel figshare` |
| `midrc` | `gen3` | `convert bagel midrc` |
| `openneuro` | `openneuro-py` | `convert bagel openneuro` |
| `zenodo` | `zenodo_get` | `convert bagel zenodo` |
| `download` | = `gitea` | `npdb download` only |
| `all` | every provider above | **recommended install** |
| `annotation-automation` | `playwright` | `--mode assist\|auto\|full-auto` (then `playwright install --with-deps chromium`) |
| `full` | `all` + `annotation-automation` | curators |

```bash
uv sync --active --extra midrc              # one provider
uv sync --active --extra all                # every provider
uv sync --active --dev --all-extras         # development: everything + test tools
pip install 'npdb[midrc] @ git+https://github.com/neuropoly/neuropoly-db'   # pip, single provider
```

> [!NOTE]
> A bare `npdb` cannot install every provider by default while `npdb[midrc]` installs only MIDRC: that needs [PEP 771 default extras](https://peps.python.org/pep-0771/), which pip and uv don't support yet. Until then, docs install `npdb[all]`. When support lands, add `default-optional-dependency-keys = ["all"]` to `[project]` in `pyproject.toml`.

End users install with a single command, without cloning:

```bash
uv tool install "npdb[all] @ git+https://github.com/neuropoly/neuropoly-db"
```

To test that path, or a limited install, from a checkout:

```bash
T=$(mktemp -d)
UV_TOOL_DIR=$T/tools UV_TOOL_BIN_DIR=$T/bin uv tool install "npdb[midrc] @ $PWD"
$T/bin/npdb convert bagel kaggle u/d ./out --cache-dir $T/c   # -> requires the 'kaggle' extra
rm -rf "$T"
```

## Native tools

`npdb` uses `dcm2niix` to convert MIDRC DICOM series and the Rust `bids-validator` executable to validate datasets before Neurobagel imaging table generation. Wheels bundle the pinned MIT-licensed [rordenlab upstream](https://github.com/rordenlab/bids-validator-rs); source/editable installs use a verified matching development executable. No JavaScript/Deno or old `bids-validate` fallback is invoked. `npdb download` needs neither tool.

### Installation

```bash
# Debian/Ubuntu (run system package installation yourself)
sudo apt-get update
sudo apt-get install -y dcm2niix build-essential

# macOS alternative
brew install dcm2niix
```

Build the pinned validator from the repository root:

```bash
git submodule update --init --recursive -- tools/bids-validator-rust
bash scripts/install_bids_validator.sh
.venv/bin/bids-validator --version
dcm2niix --version
```

The script defaults to `$VIRTUAL_ENV` or the project's `.venv`. Pass a different installation prefix as its first argument if needed. It reuses a verified matching executable when available (including the dev-container binary); otherwise it builds the vendored pinned source with `cargo build --release --locked` and installs the executable, schema, provenance and notices. Rust dependencies are pinned by Cargo.lock; source identity is in `tools/bids-validator-source.json`. Editable `uv sync` does not force native rebuilding. Normal `uv build` uses Hatchling internally to create a platform-specific wheel; uv remains the workflow tool.

The `Native validator wheels` workflow builds eight target variants and gates them on complete local-wheelhouse installation and validation without external validator/build tools. Linux checks run in a network-disabled container. Source distributions include Rust sources but still require Cargo and its dependencies to build; they are not the offline no-Rust installation route.

The validator source is a Git submodule pinned to the commit in
`tools/bids-validator-source.json`. When updating it, update that provenance
record and the runtime identity constants together. GitHub-generated source
ZIP/tar archives omit submodule contents: use an initialized checkout or the
npdb sdist instead. Build sdists only from an initialized checkout; they contain
the actual Rust source files and can build wheels without Git metadata.

The Docker build context of the dev container contains only the validator source and build files; credentials, environment files, dataset caches and extracted images are excluded. Neurobagel API, database and UI services do not use these tools.

### Validation

```bash
uv run bids-repair validate /path/to/bids --bids-version 1.11.1 --format json
```

The runner checks the raw root and each immediate derivative dataset. It emits JSON and exits nonzero for errors. `npdb convert bagel` uses this same executable before Neurobagel's imaging-table export, replacing its PyBIDS validation gate; the upstream table-generation and indexing libraries remain in use.

The pinned Rust beta checks filenames, metadata, TSV files and NIfTI headers against its embedded schema (1.2.1, BIDS 1.11.1). A zero-error report is not certification of complete official-validator parity. Warnings and original upstream issue codes are retained; unsupported scientific findings are not repaired speculatively. Arbitrary alternate schemas/target versions are explicitly rejected.

## Environment variables

Copy the template and fill in only what you need:

```bash
cp template.env .env
```

`npdb download` and `npdb convert bagel gitea` load `.env` from the **current working directory** (searching parent directories), then from the repository root as a fallback. Variables already set in the shell are never overridden. Other provider commands read the environment only: export first with `set -a; source .env; set +a`.

| Variables | Used by |
|-----------|---------|
| `NP_GITEA_APP_URL`, `NP_GITEA_APP_USER`, `NP_GITEA_APP_TOKEN` | `npdb download`, `npdb convert bagel gitea` |
| `NP_NPDB_CACHE_DIR` | Kaggle, MIDRC Discovery, optional Mendeley and Zenodo cache location |
| `NP_GIT_USER`, `NP_GIT_TOKEN` | `npdb convert bagel git` for private HTTP repositories |
| `NP_KAGGLE_*`, `NP_OPENNEURO_TOKEN`, `NP_ZENODO_TOKEN`, `NP_MENDELEY_*`, `NP_MIDRC_*`, `NP_FIGSHARE_TOKEN` | the matching provider, see [Providers](Development-Providers) |
| `NB_*`, `COMPOSE_*`, `LOCAL_GRAPH_DATA` | the development Neurobagel node, see [Neurobagel deployment](Development-Neurobagel-Deployment) |

To get NeuroData credentials, follow the user guide [docs/get-access.md](https://github.com/neuropoly/neuropoly-db/blob/main/docs/get-access.md).

## Running the tests

Always use the project environment (system `pytest` lacks the dependencies):

```bash
.venv/bin/python -m pytest -q
.venv/bin/python -m pytest -q test/test_download.py
.venv/bin/python -m pytest -q -k midrc
```

The test suite runs offline. Do not add tests that contact NeuroData or other remote services; mock the providers instead (see `test/test_download.py` for examples patching `npdb.cli.cli.load_dotenv` and the providers).
