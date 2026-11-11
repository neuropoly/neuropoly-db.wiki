# Provider: NeuroData

Convert a lab dataset from <https://data.neuro.polymtl.ca>.

## Prerequisites

- Install your [development environment](Development-Environment-Setup).

## Access

1. Set up a NeuroData account, SSH key, and read token using
   [NeuroData access procedure](https://github.com/neuropoly/neuropoly-db/blob/main/docs/get-access.md).
2. Add the credentials to your `.env` file (or `export` explicitly).

   ```bash
   NP_GITEA_APP_URL=https://data.neuro.polymtl.ca
   NP_GITEA_APP_USER=<username>
   NP_GITEA_APP_TOKEN=<token>
   ```

## Convert

1. Connect to the VPN when off campus.
2. Run with the repository name under the `datasets` organization:

   ```bash
   npdb convert bagel gitea <dataset> ./out --mode assist --headed
   ```

3. Review annotations, validation findings, and generated JSON-LD.
4. [Test and publish](Tutorial-4-NeuroData-to-Neurobagel#4-test).

## Details

The command only clones metadata and applies the shared conversion workflow.

### Agent safety

Coding agents and tests must not contact NeuroData. Inspect source or mock the
network boundary; do not run live downloads, conversions, or benchmarks.
