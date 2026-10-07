# Provider: OpenNeuro

[← Providers](Development-Providers)

Datasets from [OpenNeuro](https://openneuro.org), downloaded with `openneuro-py`.

## Install

```bash
uv sync --active --extra openneuro
```

## Access

- Public datasets: nothing to do.
- Private datasets: authenticate `openneuro-py` itself (e.g. `openneuro-py login`). `npdb` does not read `NP_OPENNEURO_TOKEN`.

## Download

```bash
npdb convert bagel openneuro <dsXXXXXX> <output> [conversion options]

npdb convert bagel openneuro ds002799 ./out
npdb convert bagel openneuro ds002799 ./out --mode auto --ai-provider ollama --ai-model neural-chat
```

## Details

- Files are downloaded into `<output>/openneuro_<dsID>`, then [unpacked and prepared](Development-Provider-Framework#preparation) and converted.
- `--cache-dir` is optional.
