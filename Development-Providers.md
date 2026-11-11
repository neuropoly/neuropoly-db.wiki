# Development: providers

Choose the dataset source, complete common setup, then follow its guide.

| Provider | Input | Required setup |
|----------|-------|----------------|
| [NeuroData](Development-Provider-NeuroData) | Lab dataset name | VPN, SSH key, NeuroData read token |
| [Git](Development-Provider-Git) | Repository URL or local path | Git; credentials for private HTTP repositories |
| [Kaggle](Development-Provider-Kaggle) | `user/dataset_name` | Cache; account credentials when required |
| [Mendeley Data](Development-Provider-Mendeley) | Dataset ID | Access token for restricted data |
| [MIDRC](Development-Provider-MIDRC) | Discovery ID/URL, file GUID, or manifest | Registration, credentials, DICOM tools; cache for Discovery |
| [OpenNeuro](Development-Provider-OpenNeuro) | `dsXXXXXX` | Client authentication for private datasets |
| [Zenodo](Development-Provider-Zenodo) | Record ID or DOI | Token for restricted data |
| [Figshare](Development-Provider-Figshare) | Article ID or DOI, collection DOI | Token for restricted data |

## Common setup

Prerequisite: [development environment](Development-Environment-Setup).

1. Add only the provider's required credential values to your environment.
   If using a local `.env`, export it before non-NeuroData commands:

   ```bash
   set -a
   source .env
   set +a
   ```

   Do not create or export a credentials file for public sources that need none.
2. Set a cache when required by the chosen provider:

   ```bash
   export NP_NPDB_CACHE_DIR="$HOME/.cache/npdb-downloads"
   ```

3. Follow the provider procedure, then review output and
   [test/publish it](Tutorial-4-NeuroData-to-Neurobagel#4-test).

## Reference

- Conversion options are shared.
- Provider pages cover only access, inputs, and source-specific requirements.
- Publish all options in the provider's [CLI help](Development-CLI-Reference).
- Use caching to ligthen large datasets download when possible.
- Indicate when users need to budget for caching, staging, extraction and downloads.
