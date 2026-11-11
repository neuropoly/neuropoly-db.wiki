# Provider: Zenodo

Convert a Zenodo record identified by a record ID or DOI.

## Prerequisites

- Complete [common setup](Development-Providers#common-setup).

## Access

> [!IMPORTANT]
> Public records need no token. Only supply it for access to private content.

Add the credentials to your `.env` file (or `export` explicitly).

```bash
NP_ZENODO_TOKEN=<token>
```

## Convert

1. Ensure enough space is available in the cache and output directories to:
   - Stage the data archives.
   - Extract the archives' content.
2. Run with a record ID:

   ```bash
   npdb convert bagel zenodo <record_id> ./out --mode assist --headed
   ```

3. Review the prepared dataset and generated JSON-LD.
4. [Test and publish](Tutorial-4-NeuroData-to-Neurobagel#4-test).

## Reference

- Cache precedence is `--cache-dir`, `NP_NPDB_CACHE_DIR`, then the XDG user cache (`~/.cache/npdb/downloads` by default).
