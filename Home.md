Welcome to the neuropoly-db wiki!

```mermaid
flowchart LR
	ACCESS[Get access] --> QUERY[Search Neurobagel]
	QUERY --> TSV[Export results TSV]
	TSV --> DOWNLOAD[npdb download]
	DOWNLOAD --> DATA[Data on your computer]
	DATA --> CURATE{Curating a dataset?}
	CURATE -- yes --> TUTORIAL[Tutorials 4-5]
	CURATE -- development --> DEV[Development hub]
```

## Using data: start here

Want to find and download NeuroPoly data? Read the **[user guide](https://github.com/neuropoly/neuropoly-db#readme)**: get access, install `npdb`, query the [Neurobagel node](https://data.neuro.polymtl.ca/bagel) and download your cohort.

For the big picture, see [Data management platform at a glance](Data-Management-Platform-At-A-Glance).

## Tutorials

- [Part 1 - Access and organize data on Duke](Tutorial-1-Duke)
- [Part 2 - Access organized data on NeuroGitea](Tutorial-2-NeuroGitea)
- [Part 3 - Find and download data with Neurobagel](Tutorial-3-Neurobagel)
- [Part 4 - Publish a NeuroGitea dataset on Neurobagel](Tutorial-4-NeuroGitea-to-Neurobagel)
- [Part 5 - Curate external datasets with npdb](Tutorial-5-npdb-Automation)

Parts 4 and 5 are about **curating** datasets. They link to the developer pages for details.

## Development

Developing `npdb`, deploying a Neurobagel node, or curating datasets in depth: go to **[Development](Development)**.
