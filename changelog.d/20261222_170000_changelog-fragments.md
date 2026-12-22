### Changed

- A change to this repository is recorded as a file in `changelog.d/`, not as a line under
  `## [Unreleased]` in `CHANGELOG.md`, so two pull requests no longer conflict on one file.
  `prepare-shared-release.yml` collects the files into the version's section when it releases.
