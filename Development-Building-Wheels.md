# Development: building wheels

**Build an npdb wheel with its bundled native validator.**

## Prerequisites:

- Python 3.12+.
- Git checkout of the [`npdb`](https://github.com/neuropoly/neuropoly-db) repository.
- uv python manager.
- Rust 1.90+ with Cargo.

### Optional (Linux foreign-architecture builds)

- Docker with emulation for the target architecture.

## Build and verify

1. Initialize the validator source:

   ```bash
   git submodule update --init --recursive -- tools/bids-validator-rust
   ```

2. Build for your current platform. By default, the builder selects a compatible
   validator bundle using the acquisition order in
   [Validator selection](#validator-selection):

   ```bash
   python tools/build_wheels.py --verify
   ```

3. Check `dist/wheels/<target>/` for the wheel, source distribution, and
   verification results.

4. Install the chosen wheel using its actual filename:

   ```bash
   uv tool install ./dist/wheels/<target>/<wheel-filename>.whl
   npdb --help
   ```

## Building a Windows wheel from Linux

### Source cross-compilation

#### Prerequisites

Install the cross-build tools:

```bash
sudo apt-get install -y clang lld llvm
cargo install --locked cargo-xwin
rustup target add x86_64-pc-windows-msvc
```

#### Build steps

Force the pinned-source Windows cross-build:

```bash
python tools/build_wheels.py --targets windows-x86_64 \
   --validator-source local --cross-compile-windows
```

> [!IMPORTANT]
> Use `--windows-runtime-dir DIR` to supply a verified local CRT override.

## `build_wheels.py` command reference

### Targets and verification

|||
|-|-|
|`--targets`| space-separated list of target platforms, aka `linux-x86_64 linux-arm64 macos-x86_64 macos-arm64 windows-x86_64` |
|`--output`| destination for built wheels |
|`--verify`| check the wheel after building |
|`--verify-existing`| check an existing wheel |
|`--cross-compile-windows`| enable cargo-xwin source fallback for Windows x86-64 from Linux |

- Foreign-architecture builds (aka `arm64` vs `x86_64`) need Docker emulation.
- MacOS and Windows wheels must be verified on a compatible host with
`--verify-existing`.

### Validator selection

| Option | Environment | Default |
|---|---|---|
| `--validator-source auto\|github\|appveyor\|local` | `NPDB_VALIDATOR_SOURCE` | `auto` |
| `--validator-version TAG` | `NPDB_VALIDATOR_VERSION` | Latest stable compatible GitHub release |
| `--windows-runtime-dir DIR` | `NPDB_WINDOWS_RUNTIME_DIR` | Automatically downloaded pinned CRT |

#### Validator sources

- `auto`: latest stable compatible release on Github or build on AppVeyor (in order of precedence).
- `github`: use only the selected GitHub release. An explicit tag must be
  available and compatible; it fails rather than selecting another source.
- `appveyor`: query the latest AppVeyor build and use only an artifact with
  source-bound provenance matching the exact source commit and matching
  schema/notices.
- `local`: compile the unchanged pinned submodule locally.

### Windows redistribution

Windows builds use Microsoft's pinned x64 CRT VSIX.

- Verified downloads are cached under `NPDB_VALIDATOR_CACHE` (default: `build/artifact-cache/windows-runtime/`).
- For controlled inputs, `--windows-runtime-dir` bypasses downloads. Supply:
  - the required x64 DLLs
  - their licenses
  - `redistribution.json`:

  ```json
  {
      "authorized": true,
      "origin": "https://visualstudio.microsoft.com/license-terms/vs2022-cruntime/",
      "version": "14.44",
      "license": "terms.txt",
      "license_sha256": "<SHA-256 of terms.txt>",
      "files": {
         "vcruntime140.dll": "<SHA-256 of the authorized DLL>"
      }
  }
  ```

## Resolving build errors on Linux

### Find your failure

> [!WARNING]
> Commands below will retry builds and may download public build inputs.

1. Open a terminal in the `neuropoly-db` checkout. Confirm you are in the right
   directory:

   ```bash
   ls pyproject.toml tools/build_wheels.py
   ```

   Both files must be listed. **If either are missing, check your directory and fix it before continuing.**

2. Run the build below. It targets the computer running the command and saves
   the output in `wheel-build.log`.

   ```bash
   set -o pipefail
   python tools/build_wheels.py --verify 2>&1 | tee wheel-build.log
   echo "Build exit status: $?"
   ```

   Wait until the command finishes. If the printed status is `0`, the build and
   verification passed; your results are in `dist/wheels/`. Stop here.

3. If the status is not `0`, display the end of the saved log:

   ```bash
   tail -n 80 wheel-build.log
   ```

4. Choose one path based on the error text:

   - `Install Docker ...` or `Cannot connect to the Docker daemon`:
     [Restore Docker access](#restore-docker-access).
   - Validator acquisition or source-build fallback failed:
     read the reported source, platform, and checksum diagnostics before
     choosing a forced source or [collecting a failure report](#collect-a-failure-report).
   - `Foreign-platform wheels cannot be verified on this host`, when building
     Windows from Linux: [Verify a Windows wheel](#verify-a-windows-wheel).
   - Any other error, or a generic `Command failed ...`:
     [Collect a failure report](#collect-a-failure-report). Do not guess at
     changes to source files, approved hashes, or dependencies.

### Restore Docker access

1. Run:

   ```bash
   docker info
   ```

2. If it fails, start Docker Desktop on the host and wait until it reports that
   the engine is running. On a system using a managed Docker service instead,
   ask the host administrator to start it or grant your account access.
   If you are inside the VS Code dev container, do this on the host computer,
   not inside the container.

3. Run `docker info` again in the build terminal. Continue only when it prints
   server information without a connection or permission error.

4. Repeat step 2 of [Find your failure](#find-your-failure). A printed build exit
   status of `0` confirms the repair worked.

### Force a Linux ARM64 source build

1. Confirm `docker info` succeeds. If it does not, complete
   [Restore Docker access](#restore-docker-access) first.

2. Remove the release-version setting from this terminal and build:

   ```bash
   unset NPDB_VALIDATOR_VERSION
   set -o pipefail
   python tools/build_wheels.py --targets linux-arm64 \
     --validator-source local --verify 2>&1 | tee wheel-build.log
   echo "Build exit status: $?"
   ```

3. Wait for completion. Status `0` means the verified wheel is in
   `dist/wheels/linux-arm64/`. If you get `exec format error`, the host cannot
   run the ARM64 build container. Use an ARM64 host with Docker and repeat these
   steps, or ask the host administrator to enable ARM64 Docker emulation.
   For any other nonzero result, [collect a failure report](#collect-a-failure-report).

### Verify a Windows wheel

Use this path when a Linux build rejects `--verify` for `windows-x86_64`.
You need a Windows x86-64 computer with Python 3.12+ and the same source checkout.

1. On Linux, build without `--verify`:

   ```bash
   set -o pipefail
   python tools/build_wheels.py --targets windows-x86_64 \
     --validator-source auto 2>&1 | tee wheel-build.log
   echo "Build exit status: $?"
   ```

   If you specifically need local Rust compilation, use the command in
   [Source cross-compilation](#source-cross-compilation) instead.
   Do not continue if the build fails.

2. Copy `dist/wheels/windows-x86_64/` from Linux into
   `dist/wheels/windows-x86_64/` in the Windows checkout. Include the entire
   directory, not just a filename written in the log.

3. Open Git Bash in the Windows checkout. Download the dependency wheels:

   ```bash
   set -o pipefail
   python -m pip wheel --prefer-binary \
     --wheel-dir dist/wheels/windows-x86_64/wheelhouse \
     dist/wheels/windows-x86_64/*.whl 2>&1 | tee wheel-build.log
   echo "Dependency preparation exit status: $?"
   ```

   Wait for this command to finish successfully before continuing.

4. Verify the transferred wheel:

   ```bash
   python tools/build_wheels.py --targets windows-x86_64 \
     --verify-existing 2>&1 | tee -a wheel-build.log
   echo "Verification exit status: $?"
   ```

5. Require status `0`. Check that
   `dist/wheels/windows-x86_64/validator-sizes.json` has a modification time from
   this run. If verification fails, do not distribute the wheel;
   [collect a failure report](#collect-a-failure-report).

### Collect a failure report

Use this path when the steps above do not resolve the failure.

1. Open `wheel-build.log` in your editor. Go to the end of the file and search
   upward for `error:`. If it says only `Command failed`, search upward for
   `error[`, `Exception`, or `Traceback`. Copy the error and the preceding command
   line that starts with `+`. Include any package name, file location, and
   download URL shown next to the error.

2. Record the build environment:

   ```bash
   python --version
   python -c "import platform; print(platform.system(), platform.machine())"
   git rev-parse --short HEAD
   git submodule status -- tools/bids-validator-rust
   git -C tools/bids-validator-rust status --short
   ```

3. Send the maintainer your exact build command, the output from step 2, and the
   log excerpt from step 1. Review the excerpt for tokens, credentials, and
   private paths before sharing it. State whether you ran on the host or in the
   dev container.

4. Stop until the cause is identified. Do not bypass checksum checks, reset
   local submodule edits, or patch upstream Rust files to force a build.

**Extra diagnostic for maintainers:** on a matching host, rerun a native
build-hook failure with `HATCH_VERBOSE=1 uv build --wheel --out-dir dist/debug`.
This enables the backend traceback, may download build inputs, and does not
perform installed-wheel acceptance.

`HATCH_VERBOSE` is not forwarded into the wheel builder's Linux containers;
setting it on the host does not enable container tracebacks.

## Updating the validator

Keep the pinned validator submodule and its source-tree digest unchanged during
ordinary builds. Review the acquired artifact's source revision, checksums,
runtime requirements, matching schema, and notices. Never patch upstream
Rust/Cargo sources in place.

To regenerate the notice snapshot after a dependency/source update:

```bash
mkdir -p build
cargo metadata --locked --format-version 1 \
  --manifest-path tools/bids-validator-rust/Cargo.toml > build/validator-metadata.json

python tools/validator_appveyor.py --write-notices build/validator-metadata.json
```

Review the snapshot and update its manifest hash. Source archives generated by
GitHub omit submodules; use an initialized checkout or the npdb sdist.
