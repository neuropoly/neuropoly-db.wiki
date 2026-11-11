# Development: building wheels

**Build an npdb wheel with its bundled native validator.**

## Prerequisites:

- Python 3.12+.
- Git checkout of the [`npdb`](https://github.com/neuropoly/neuropoly-db) repository.
- uv python manager.
- Rust 1.90+.

### Optional (linux cross-compilation):

- Docker with QEMU platforms.
- Native linker for Rust.

## Build and verify

1. Initialize the validator source:

   ```bash
   git submodule update --init --recursive -- tools/bids-validator-rust
   ```

2. Build for your current platform:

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

### Local cross-compilation

#### Prerequisites:

- Clang/LLVM.
- cargo-xwin.

#### Build steps

1. Install the cross-build tools:

   ```bash
   sudo apt-get install -y clang lld llvm
   cargo install --locked cargo-xwin
   rustup target add x86_64-pc-windows-msvc
   ```

2. Build the validator with cross-compiling tools activated:

   ```bash
   python tools/build_wheels.py --targets windows-x86_64 \
     --validator-source local --cross-compile-windows
   ```

## `build_wheels.py` command reference

### Targets and verification

|||
|-|-|
|`--targets`| space-separated list of target platforms, aka `linux-x86_64 linux-arm64 macos-x86_64 macos-arm64 windows-x86_64` |
|`--output`| destination for built wheels |
|`--verify`| check the wheel after building |
|`--verify-existing`| check an existing wheel |

- Foreign-architecture builds (aka `arm64` vs `x86_64`) need Docker emulation.
- MacOS and Windows wheels must be verified on a compatible host with
`--verify-existing`.

### Validator selection

| Option | Environment | Default |
|---|---|---|
| `--validator-source github\|appveyor\|local` | `NPDB_VALIDATOR_SOURCE` | `github` |
| `--validator-version <tag>` | `NPDB_VALIDATOR_VERSION` | Latest stable GitHub release |
| `--windows-runtime-dir <directory>` | `NPDB_WINDOWS_RUNTIME_DIR` | Checksum-pinned Microsoft CRT download |

#### Validator sources

- `github`: checksum-verified official release; schema and notices match its commit.
- `appveyor`: approved pinned jobs and notice snapshot.
- `local`: compile the unchanged pinned submodule.

### Windows redistribution

Windows builds required DLLs from Microsoft's pinned x64 CRT VSIX.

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
   - `No GitHub asset for linux-arm64`:
     [Build Linux ARM64](#build-linux-arm64).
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

### Build Linux ARM64

Use this path for `No GitHub asset for linux-arm64`. It selects compilation from
the pinned source rather than a release download.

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
     --validator-source github 2>&1 | tee wheel-build.log
   echo "Build exit status: $?"
   ```

   If you specifically need local Rust compilation, use the command in
   [Local cross-compilation](#local-cross-compilation) instead.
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

Keep the pinned submodule, `src/npdb/external/validator-source.json`, source-tree
digest, and `validator-appveyor.json` consistent for AppVeyor/local builds. Review artifact source
revision, hashes, runtime requirements, and license notices before approval.
Never patch upstream Rust/Cargo sources in place.

To regenerate the notice snapshot after a dependency/source update:

```bash
cargo metadata --locked --format-version 1 \
  --manifest-path tools/bids-validator-rust/Cargo.toml > /tmp/validator-metadata.json

python tools/validator_appveyor.py --write-notices /tmp/validator-metadata.json
```

Review the snapshot and update its manifest hash. Source archives generated by
GitHub omit submodules; use an initialized checkout or the npdb sdist.
