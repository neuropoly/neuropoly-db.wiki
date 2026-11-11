# Provider: Kaggle

Convert a dataset identified by `user/dataset_name`.

## Prerequisites

- Complete [common setup](Development-Providers#common-setup).

## Access

> [!WARNING]
> Kaggle requires credentials. Set them as prescribed below.

### Local credentials (to `npdb`)

Add the credentials to your `.env` file (or `export` explicitly).

```bash
KAGGLE_USERNAME=<user>
KAGGLE_KEY=<key>
```

### Global credentials

Alternatively, save your json credentials under your home directory at `~/.kaggle/kaggle.json`.

## Convert

1. Ensure enough space is available in the cache and output directories to:
   - Stage the data archives.
   - Extract the archives' content.
2. Run:

   ```bash
   npdb convert bagel kaggle user/dataset_name ./out \
     --cache-dir "$HOME/.cache/npdb-downloads" --mode assist --headed
   ```

3. Review annotations and generated JSON-LD.
4. [Test and publish](Tutorial-4-NeuroData-to-Neurobagel#4-test).

## Reference

- A cache is required: use `--cache-dir` or `NP_NPDB_CACHE_DIR`.
- Conversion may modify the prepared dataset and invalidate cache.
