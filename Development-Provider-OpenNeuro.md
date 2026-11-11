# Provider: OpenNeuro

Convert an OpenNeuro dataset identified by `dsXXXXXX`.

## Prerequisites

- Complete [common setup](Development-Providers#common-setup).

## Access

> [!IMPORTANT]
> Public datasets need no token. Only supply it for access to private content.

To authenticate, you must first run the `openneuro-py` login command in the same terminal you will run the conversion command:

```bash
openneuro-py login
```

## Convert

1. Ensure enough space is available in the output directory to stage the dataset.
2. Run:

   ```bash
   npdb convert bagel openneuro ds002799 ./out --mode assist --headed
   ```

3. Review annotations and generated JSON-LD.
4. [Test and publish](Tutorial-4-NeuroData-to-Neurobagel#4-test).

## Reference

- Cache for this provider is not implemented yet.
- Authentication via environment variables is not possible.
