# Provider: Zenodo

[← Providers](Development-Providers)

Records from [Zenodo](https://zenodo.org), downloaded with `zenodo_get`.

## Install

```bash
uv sync --active --extra zenodo
```

## Access

- Public records: nothing to do.
- Restricted or embargoed records: a Zenodo access token, passed with `--token` or exported:

  ```bash
  export NP_ZENODO_TOKEN=<token>
  ```

  `npdb` hands it to `zenodo_get` as `ZENODO_ACCESS_TOKEN`.

## Download

```bash
npdb convert bagel zenodo <record_id_or_doi> <output> [conversion options]

npdb convert bagel zenodo <record_id> ./out
npdb convert bagel zenodo 10.5281/zenodo.<record_id> ./out --token "$NP_ZENODO_TOKEN"
```

## Details

- All record files are downloaded into `<output>/zenodo_<record>`, then archives are [extracted](Development-Provider-Framework#unpacking), the dataset prepared and converted.
- `--cache-dir` is accepted, but the current manager downloads straight into the fetch directory. Leave room on the output disk for archives **and** their extracted content.
