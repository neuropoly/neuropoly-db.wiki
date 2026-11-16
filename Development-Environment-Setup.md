# Development: environment setup

Choose one setup procedure, then run the verification steps.

## VS Code dev container

### Prerequisites

- Docker.
- VS Code.
- Dev Containers extension.

### Setup

1. Clone and initialize the public submodules:

   ```bash
   git clone https://github.com/neuropoly/neuropoly-db.git
   cd neuropoly-db
   git submodule update --init --recursive -- neurobagel-recipes tools/bids-validator-rust
   ```

2. Open the folder in VS Code and run **Dev Containers: Reopen in Container**.
3. Wait for post-create setup to finish before running commands.

## Local installation

### Prerequisites

- Python 3.12+.
- [uv](https://docs.astral.sh/uv/).
- `git`.
- `git-annex`.

### Building from validator source

#### Additional prerequisites

- Rust 1.90+.
- Cargo.
- A native linker (such as `ld`).

### Setup

1. Clone and initialize the checkout using step 1 above.

2. Install dependencies and activate the environment:

   ```bash
   uv sync --dev
   source .venv/bin/activate
   ```

3. Install the development validator:

   ```bash
   bash scripts/install_bids_validator.sh
   ```


4. For browser-assisted annotation, install Chromium:

   ```bash
   uv run playwright install --with-deps chromium
   ```

5. For DICOM conversion, install `dcm2niix` using your system package manager.

## Verify

1. Check the command and validator:

   ```bash
   .venv/bin/npdb --help
   .venv/bin/bids-validator --version
   ```

2. Run focused offline tests, for example:

   ```bash
   .venv/bin/python -m pytest -q test/test_download.py
   ```

Next: [Development tasks](Development#tasks).

## Reference

### Credentials

Copy `template.env` to `.env` only when needed, without replacing an existing
credentials file. Fill in the relevant provider values and never commit secrets.
NeuroData commands load `.env`; other providers require exported variables.
See [provider setup](Development-Providers#common-setup).

### Tests

To run the offline suite:

```bash
.venv/bin/python -m pytest -q
```

Do not run live provider conversions to verify documentation.

### Native tools

Editable dependency installation does not rebuild the `bids-validator`. The
installer and builders acquire a validator bundle whose executable, schema,
identity, and provenance correspond to the same release. Installed runtimes use
that bundle offline; they do not check for updates.

Build a validator bundle from the checkout:

```bash
python tools/build_validator.py --output DIR
```

To install it directly into a prefix:

```bash
python tools/build_validator.py --install PREFIX
```

Both `tools/build_validator.py` and `tools/build_wheels.py` accept the following
selection options and environment variables:

| Selection | Option | Environment | Default |
|---|---|---|---|
| Acquisition route | `--validator-source auto\|github\|appveyor\|local` | `NPDB_VALIDATOR_SOURCE` | `auto` |
| GitHub release tag | `--validator-version TAG` | `NPDB_VALIDATOR_VERSION` | Latest stable compatible release |
| Verified Windows CRT directory | `--windows-runtime-dir DIR` | `NPDB_WINDOWS_RUNTIME_DIR` | Automatically downloaded pinned CRT |

**Wheel builds and cross-compilation have a separate
[procedure](Development-Building-Wheels).**
