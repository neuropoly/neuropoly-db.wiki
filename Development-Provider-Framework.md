# Development: provider framework

Add a source for conversion with `npdb convert bagel` and dataset download with `npdb download`.

Prerequisite: [development environment](Development-Environment-Setup).

## Add a provider

1. Define accepted identifiers, public/private access, payload layout, required
   credentials/cache, and the canonical landing URL.
2. Add its key to `ProviderName` in [`npdb/managers/model.py`](../src/npdb/managers/model.py).
3. Implement a `ProviderManager` in [`npdb/managers/`](../src/npdb/managers/).
   1. Implement `fetch()` to download the data into a staging
   root.
   2. Set the return value of the `fetch()` method to the result of calling `prepare_fetched()` on the stage data.
4. Add necessary python dependencies using `uv add`
5. Create new environment variables in `template.env` for required credentials. **Do not write their values if secret**.
6. Add your provider's construction to `ProviderManagerFactory.create` in [`npdb/factories.py`](../src/npdb/factories.py).
7. Create a Typer command in [`npdb/cli/cli.py`](../src/npdb/cli/cli.py), forwarding configuration
   through `_provider_call()`.
8. Create tests for your provider in `test/test_<provider>.py` covering offline usage, data preparation, and conversion.
9. Add adequacy tests for the provider in [`test/test_provider_adequacy.py`](../test/test_provider_adequacy.py).
10. Run focused tests:

    ```bash
    .venv/bin/python -m pytest -q test/test_<provider>.py test/test_provider_adequacy.py
    ```

11. Document the provider's usage and configuration in a new wiki guide, named `Development-Provider-<provider>.md`.

## Reference

### Provider contract

- `fetch()` returns a prepared dataset path, not merely a download directory.
- The shared CLI stages under `<output>/<provider>_<dataset_id>`.
- Collections/multi-file sources call `prepare_fetched()` only once after all components are fetched.
- Required tools use `require_executable()` to check availability.
- Thoroughly describe usage and configuration in the command help when optional source-specific configuration is absent.

### Shared cache rule

`--cache-dir` takes precedence over `NP_NPDB_CACHE_DIR`. Providers can require
a cache for all fetches or only large-source inputs. **Do not silently store a
large download in disposable storage.**

### Acceptance tests

- The providers adequacy test must check preparation, validation, and JSON-LD output.
- Use fixtures to create lightweight test data. **Do not trigger large download on the provider**.
- Use `Mocks` to prevent network calls, simulate responses and block/replace large data download.
- Good examples are located in existing tests for other providers, such as :
  - [`test/test_figshare.py`](../test/test_figshare.py)
  - [`test/test_mendeley.py`](../test/test_mendeley.py)
  - [`test/test_midrc.py`](../test/test_midrc.py)
