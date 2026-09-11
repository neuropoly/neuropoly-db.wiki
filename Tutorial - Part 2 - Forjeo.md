# Access organized data on Forjeo (previously NeuroGitea)

[Forjeo](https://forgejo.org/) is a platform for hosting and managing Git repositories, similar to GitHub and GitLab. It allows users to collaborate on projects, track changes, and manage code efficiently. It is particularly useful for research projects that involve code development, version control, and collaborative work, ensuring that all team members have access to the latest updates and can contribute effectively. The NeuroPoly lab hosts its own instance, [NeuroForge](https://data.neuro.polymtl.ca), which contains many datasets organized following the [BIDS standard](https://bids.neuroimaging.io/).

## Prerequisites

NeuroForge hosts both the imaging data and its associated metadata. While the `git` protocol can handle the lightweight metadata files efficiently, it is not suitable for large imaging data. Instead, it uses `git-annex` to index those.

1. Install [git](https://git-scm.com/install/linux).

2. Install [git-annex](https://git-annex.branchable.com/install/).

3. If not done already, run the [initial NeuroForge account setup](https://intranet.neuro.polymtl.ca/data/git-datasets.html#initial-setup).

## Accessing NeuroForge

1. Naviguate to [[data.neuro.polymtl.ca]] and log in with your GE credentials.

2. Select the `datasets` organization and browse its content.

3. Select the `whole-spine` dataset.

4. Peruse through the dataset content to familiarize yourself with its structure and files.

## Copying the data locally

1. Go back to the main page of the `whole-spine` repository.

2. Click on the `Clone` button to copy the repository URL.

3. Open a terminal on your local machine and navigate to the directory where you want to clone the repository.

4. Clone the repository using the URL you copied earlier. For example:

   ```bash
   git clone <repository_url>
   cd whole-spine
   ```

5. Naviguate to a specific subject and session within the dataset and open the `anat` folder.

6. Open a metadata file (e.g., `sub-01/ses-01/anat/sub-01_ses-01_T1w.json`) to inspect its contents. You should see a JSON structure containing various metadata fields related to the imaging session.

7. In the same folder, open an imaging file (e.g., `sub-01/ses-01/anat/sub-01_ses-01_T1w.nii.gz`) to inspect its contents. The file should contain a single line, a reference to the actual data stored by `git-annex`.

8. Naviguate back to the root of the `whole-spine` repository.

9. Run the following block of `git-annex` commands to retrieve the actual imaging data :

   ```bash
   git annex init
   git annex dead here
   git annex get
   ```
