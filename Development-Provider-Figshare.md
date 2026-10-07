# Provider: Figshare

[← Providers](Development-Providers)

Articles and collections from [Figshare](https://figshare.com). Core dependencies only, nothing to install (`npdb[figshare]` is accepted and adds nothing).

## Access

- Public records: nothing to do.
- Private or access-controlled content: a Figshare token, passed with `--token` or exported:

  ```bash
  export NP_FIGSHARE_TOKEN=<token>
  ```

## Download

```bash
npdb convert bagel figshare <article_id_or_doi> <output> [conversion options]

npdb convert bagel figshare <article_id> ./out
npdb convert bagel figshare 10.6084/m9.figshare.c.7372564 ./out --mode auto
```

Accepts an article ID, a bare DOI or a `https://doi.org/` URL.

## Details

- Collection DOIs are resolved through the collection's paginated article list; files from every member article are downloaded.
- All files are staged in one shared directory and prepared **once**, after every article is fetched.
- Duplicate filenames within a fetch raise an error instead of overwriting another article's files. Re-running a fetch can replace files from a previous run.
- Downloads follow HTTP redirects (including signed storage URLs); errors from the final endpoint are reported.
