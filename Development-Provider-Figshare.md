# Provider: Figshare

Convert a Figshare article ID, article DOI, or collection DOI.

## Prerequisites

- Complete [common setup](Development-Providers#common-setup).

## Access

> [!IMPORTANT]
> Public records need no token. Only supply it for access to private content.

Add the credentials to your `.env` file (or `export` explicitly).

```bash
NP_FIGSHARE_TOKEN=<token>
```

## Convert

1. Ensure enough space is available in the output directory to:
   - Stage the data archives.
   - Extract the archives' content.
2. Run:

   ```bash
   npdb convert bagel figshare 33212928 ./out --mode assist --headed
   ```

3. Review the prepared dataset and generated JSON-LD.
4. [Test and publish](Tutorial-4-NeuroData-to-Neurobagel#4-test).

## Reference

- Collection DOIs fetch member articles into one staging root.
- Duplicate filenames across articles fail rather than overwriting within the same fetch.
- `--token` overrides the environment token.
- `--cache-dir` is not implemented yet.
