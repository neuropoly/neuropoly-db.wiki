# Access and organize data on Duke

[Duke](https://intranet.neuro.polymtl.ca/data/duke.html) hosts raw data from acquisition devices and questionnaires, as well as projects. Very little standardization is imposed on the organization of this data. This part of the tutorial is exploratory. It will guide you through accessing the data available on Duke, as well as present you some strategies used to organize and manage data efficiently for a research project.

```mermaid
flowchart LR
	MRI[Duke mri: raw DICOM + questionnaires] --> CONVERT[Convert and review]
	CONVERT --> NIFTI[NIfTI images + metadata]
	NIFTI --> BIDS[Organize as BIDS]
	PROJECTS[Duke projects] --> CURATE[Project-specific organization]
	BIDS --> CURATE
	CURATE --> FORGE[Share curated dataset on NeuroGitea]
```

[[images/duke_data_tree.png|alt=Duke data tree]]

## `mri`

The `mri` directory contains raw MRI data acquired from various scanning sessions stored in [DICOM](https://www.dicomstandard.org/using/overview) format, the standard data format used by MRI scanners and other medical imaging devices. This includes structural, functional, and diffusion MRI data. Datasets are typically organized by subject and session, though the exact structure vary depending on the site aqcuiring the data and the specific acquisition protocols used.

Research projects most often never use the raw DICOM files directly. Instead, they convert the data into analysis-ready formats, the most popular being [NIfTI](https://brainder.org/2012/09/23/the-nifti-file-format/) (`.nii` or `.nii.gz`). Nowadays, most datasets follow the [BIDS](https://bids.neuroimaging.io/) standard, which organizes NIfTI files along with metadata in a consistent and repeatable way. Many command-line tools exist to automate this conversion, such as [dcm2niix](https://github.com/rordenlab/dcm2niix) and [HeuDiConv](https://github.com/nipy/heudiconv), though their efficiency widely depends on the structure of the dataset being converted. Some Graphical User Interface (GUI) also exist, like [BIDSVue](https://bidsvue.org/), that wraps most common command-lines with review capabilities, making it easier to correct errors made by the conversion tool and ensure compliance with the BIDS standard.

## `projects`

The `projects` directory contains organized research projects. Each project typically has its own subdirectory, which may include processed data, analysis scripts, results and documentation. Unlike the raw mri data, the structure within each project is often standardized according to the needs of the research team, making it easier to navigate and manage the data relevant to a specific study.

Next: [Part 2 - Access organized data on NeuroGitea](Tutorial-2-NeuroGitea)
