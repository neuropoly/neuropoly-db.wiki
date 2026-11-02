# Provider: Figshare

[← Providers](Development-Providers)

Articles and collections from [Figshare](https://figshare.com). Core dependencies only, nothing to install (`npdb[figshare]` is accepted and adds nothing).

```mermaid
sequenceDiagram
  actor User
  participant CLI as npdb convert bagel figshare
  participant API as Figshare API
  participant Cache as Persistent verified cache
  participant Stage as Shared staging root
  participant Prep as Shared preparation
  participant Pipeline as Conversion pipeline
  User->>CLI: Article ID or DOI
  CLI->>API: Resolve DOI / enumerate collection articles
  loop Each article
    CLI->>API: Read metadata and file URLs
    alt Cached file matches size and MD5
      Cache-->>Stage: Copy verified file
    else Missing or stale
      API-->>Cache: Download files (follow redirects)
      Cache-->>Stage: Copy verified file
    end
  end
  CLI->>Prep: Prepare combined root once
  CLI->>Pipeline: Validate, annotate, export
  Pipeline-->>User: JSON-LD output
```

## Access

- Public records: nothing to do.
- Private or access-controlled content: a Figshare token, passed with `--token` or exported:

  ```bash
  export NP_FIGSHARE_TOKEN=<token>
  ```

## Download

```bash
npdb convert bagel figshare <article_id_or_doi> <output> [--cache-dir <cache>] [conversion options]

npdb convert bagel figshare <article_id> ./out
npdb convert bagel figshare 33212928 ./out --cache-dir "$HOME/.cache/npdb-downloads"
npdb convert bagel figshare 10.6084/m9.figshare.c.7372564 ./out --mode auto
```

Accepts an article ID, a bare DOI or a `https://doi.org/` URL.

Verified downloads are cached automatically. Cache location precedence is `--cache-dir`, then `NP_NPDB_CACHE_DIR`, then `$XDG_CACHE_HOME/npdb/downloads` (or `~/.cache/npdb/downloads` when `XDG_CACHE_HOME` is unset).

## Details

- Collection DOIs are resolved through the collection's paginated article list; files from every member article are downloaded.
- All files are staged in one shared directory and prepared **once**, after every article is fetched.
- Duplicate filenames within a fetch raise an error instead of overwriting another article's files. Re-running a fetch can replace files from a previous run.
- Downloads follow HTTP redirects (including signed storage URLs); errors from the final endpoint are reported.

## Cache

- Layout: `<cache-dir>/figshare/<article_id>/<filename>`. Article metadata (and authorization) is fetched on every run.
- Entries are reused only when their size and MD5 (`computed_md5`, else `supplied_md5`) match the current article metadata. Mismatched entries are downloaded again.
- Without size or MD5 metadata, the file bypasses the cache and is downloaded straight into the output directory.
- Every download and staged copy is written to a temporary file, checked against the metadata, then renamed. A checksum mismatch raises an error and leaves no partial file.
- The cache must not overlap the output directory, and symlinked destinations are refused. File names containing path separators are rejected.
- No automatic eviction. Remove old entries under `<cache-dir>/figshare/` manually when no fetch is running.
