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

### Linux ARM64

#### Additional prerequisites

- Rust 1.90+.
- Cargo.
- Native linker (like `ld`).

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

   On Linux ARM64, add `--validator-source local`.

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

Editable dependency installation does not rebuild the `bids-validator`. The installer
downloads the latest stable GitHub release or reuses its verified matching bundle.

Build `npdb` with a custom validator using the command:

```bash
uv run npdb build --validator-source <source>
```

Use the table below to select the right validator source.

| Selection | Installer option |
|---|---|
| Specific GitHub release | `--validator-version <tag>` |
| Approved AppVeyor binary | `--validator-source appveyor` |
| Pinned source, including Linux ARM64 | `--validator-source local` |

**Wheel builds and cross-compilation have a separate
[procedure](Development-Building-Wheels).**
