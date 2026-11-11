# Development: CLI reference

Use command help for the complete arguments, options, and defaults:

```bash
npdb --help
npdb convert bagel <provider> --help
```

## Command map

| Command | Task guide |
|---------|------------|
| `npdb download` | [Download data](https://github.com/neuropoly/neuropoly-db/blob/main/docs/download-data.md) |
| `npdb standardize bids` | [Participant standardization](Development-Standardization) |
| `npdb repair bids` / `npdb repair recover` | [BIDS repair](Development-BIDS-Repair) |
| `npdb convert bagel local` | [Ingestion](Development-Ingestion) |
| `npdb convert bagel <provider>` | [Providers](Development-Providers) |

## Shared conversion options

| Option | Purpose |
|--------|---------|
| `--mode` | Choose manual, assist, auto, or full-auto annotation. |
| `--phenotype-dict`, `--header-map` | Customize participant mappings. |
| `--bids-version`, `--suffix-alias` | Supply explicit repair inputs. |
| `--bids-severity-threshold` | Set the final allowed severity; default is warning. |
| `--extend-modalities` / `--neurobagel-modalities` | Enable NeuroPoly extensions or stock mappings. |
| `--headed`, `--timeout`, `--artifacts-dir` | Configure browser execution and evidence. |
| `--ai-provider`, `--ai-model` | Configure AI suggestions; provide both together. |

These are reference choices, not steps to add to every invocation.
Provider-specific access and cache requirements belong in the provider guide.
