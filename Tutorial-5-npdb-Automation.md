# Curate external datasets with npdb

Prerequisites: the environment and test node from the
[curation workflow](Tutorial-4-NeuroData-to-Neurobagel).

## Steps

1. Choose a [provider](Development-Providers) and complete its access/cache setup.
2. Convert a dataset. For a public OpenNeuro dataset:

   ```bash
   npdb convert bagel openneuro ds002799 ./out --mode assist --headed
   ```

3. Review annotations, validation findings, and generated JSON-LD.
   If conversion fails validation, inspect the reported manifest before retrying.
4. Test and submit the output using the
   [curation test procedure](Tutorial-4-NeuroData-to-Neurobagel#4-test).

## Reference

Providers fetch and prepare a staged dataset before the shared conversion.
Large downloads may need cache space in addition to extracted output space.
Automation choices and their review requirements are described in
[Annotation modes](Development-Ingestion#annotation-modes).
