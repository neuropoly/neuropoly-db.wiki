# Development

## Start contributing

1. Set up the [development environment](Development-Environment-Setup).
2. Make a focused change and run the relevant offline tests.
3. Review the diff and submit a pull request.

## Tasks

| Task | Guide |
|------|-------|
| Build distributable wheels | [Building wheels](Development-Building-Wheels) |
| Add or change a provider | [Provider framework](Development-Provider-Framework) |
| Find a command | [CLI reference](Development-CLI-Reference) |
| Understand the system | [Architecture](Development-Architecture) |

## Contributor rules

- Do not contact NeuroData from coding agents or tests. Mock network boundaries.
- Do not modify upstream submodules to implement npdb changes.
- Keep user procedures in `docs/`; curation, development, and operations belong here.
- Follow the repository's
  [documentation rules](https://github.com/neuropoly/neuropoly-db/blob/main/.github/instructions/documentation.instructions.md).
- Use **NeuroData** for the lab server and **Forgejo** for the hosting software.

## Wiki changes

The wiki is a separate GitHub repository checked out as `wiki/`.
Initialize it with `git submodule update --init -- wiki` when needed.
Publish wiki changes in that repository, then update the parent gitlink to the
published commit. Uncommitted wiki edits are not included in the parent's pin.
