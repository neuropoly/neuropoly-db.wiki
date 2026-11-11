# Provider: Mendeley Data

Convert a Mendeley dataset using its dataset ID.

## Prerequisites

- Complete [common setup](Development-Providers#common-setup).

## Access

> [!IMPORTANT]
> Public datasets need no token. Only supply it for access to restricted data.

Add the credentials to your `.env` file (or `export` explicitly).

```bash
NP_MENDELEY_ACCESS_TOKEN=<token>
```

## Convert

1. Ensure enough space is available in the cache and output directories to:
   - Stage the data archives.
   - Extract the archives' content.
2. Run:

   ```bash
   npdb convert bagel mendeley yd695ynbdz ./out \
     --cache-dir "$HOME/.cache/npdb-downloads" --mode assist --headed
   ```

3. Review the output and provenance.
4. [Test and publish](Tutorial-4-NeuroData-to-Neurobagel#4-test).

## Reference

- The CLI accepts a dataset ID; **do not use DOI URLs**.
- Downloads use a verified persistent cache. Location precedence is `--cache-dir`,
`NP_NPDB_CACHE_DIR`, then the XDG user cache (`~/.cache/npdb/downloads` by default).
  - Files with integrity metadata are verified before reuse.
  - There is no automatic eviction or byte-range resume.
- To retry annotation without fetching again, use [local ingestion](Development-Ingestion) on the prepared dataset.
