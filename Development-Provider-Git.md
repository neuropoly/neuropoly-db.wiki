# Provider: Git

Convert a BIDS dataset from a local or online git repository.

## Prerequisites

- Complete [common setup](Development-Providers#common-setup).
- `git`.

## Access

> [!IMPORTANT]
> Public and local repositories need no credentials. Only supply them for access to private repositories.

Add the credentials to your `.env` file (or `export` explicitly).

```bash
NP_GIT_USER=<user>
NP_GIT_TOKEN=<token>
```

## Convert

1. Ensure enough space is available in the cache and output directories to:
   - Stage the data archives.
   - Extract the archives' content.
2. Run:

   ```bash
   npdb convert bagel git https://github.com/OpenNeuroDatasets/ds002799.git ./out \
     --mode assist --headed
   ```

3. Review the prepared dataset and generated JSON-LD.
4. [Test and publish](Tutorial-4-NeuroData-to-Neurobagel#4-test).

## Reference

- Use a `/tree/<ref>` URL suffix to select a commit or branch.
- The repository is staged under the output directory, unless `--cache-dir` is used.
- Git metadata can contain unfetched references (annex/lfs/submodule).
