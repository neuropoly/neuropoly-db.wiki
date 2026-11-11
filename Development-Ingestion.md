# Development: ingestion into Neurobagel

Convert an existing BIDS dataset into Neurobagel JSON-LD.
For remote sources, use the same workflow through a
[provider](Development-Providers).

### Prerequisites

- a [development environment](Development-Environment-Setup).
- a BIDS dataset with participant metadata.
- a stable landing/access URL to that dataset.

## Convert a local dataset

> [!WARNING]
> Conversion can rename files and edit metadata **in the input dataset**.
> Work on a copy if the source must remain unchanged.

1. Inspect the structural repair plan:

   ```bash
   npdb repair bids ./my-bids --dry-run
   ```

2. Convert with browser review:

   ```bash
   npdb convert bagel local ./my-bids https://example.org/my-bids ./out \
     --access-type public --mode assist --headed
   ```

   Use the dataset's real landing URL and access conditions.
3. Review the generated JSON-LD, provenance, and any validation findings.
4. Test and publish using the
   [curation workflow](Tutorial-4-NeuroData-to-Neurobagel#4-test).

## Reference

### Annotation modes

| Mode | Behavior |
|------|----------|
| `manual` (default) | Interactive manual annotation. |
| `assist` | Browser-assisted annotation and user review. |
| `auto` | Scripted annotation with bounded fuzzy/AI mappings. |
| `full-auto` | Scripted annotation with more permissive mappings, without review prompts. |

> [!IMPORTANT]
> Review output and provenance **for all automated modes**.

### Custom phenotype mappings

Use `--header-map` and `--phenotype-dict` to customize how a participant's phenotype is converted to valid JSON-LD. See [Participants standardization](Development-Standardization#reference).

<a id="extending-imaging-modality-support"></a>

### Imaging modalities

If the modality of your imaging data does not exist yet in either the stock Neurobagel language, or NeuroPoly's extensions, you should see a `vocab_extension_pending` warning in your conversion provenance results. See
[node vocabulary management](Development-Neurobagel-Node-Management#add-a-modality-term) to add your term and try conversion again. **Don't forget to share thow new term with `neuropoly-db` so they are available to all**.
