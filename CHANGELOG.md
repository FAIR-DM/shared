# Changelog

All notable changes to this repository are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- The documented `main-status.yml` caller now grants `contents: read` as well as `issues: write`.
  With only `issues: write`, GitHub fails the caller's whole workflow at startup.

## [v0.2.0] - 2026-12-21

### Added

- `main-status.yml` opens one issue, "Tests failing on main", when the tests fail on a push to
  `main`, rewrites it with the latest failing run, and closes it when they pass.
- `fix-lockfile-conflicts.yml` merges `main` into open pull requests whose only conflicts are
  `uv.lock` or `package-lock.json`, regenerating each lockfile.
- `prepare-release.yml` collects changelog fragments from `changelog.d/` with scriv when there are
  any, and keeps its earlier behaviour when there are none. `templates/scriv.toml` holds the
  settings, and `unreleased-changes.yml` reports whether every waiting fragment is a fix.
- Tests for the scripts embedded in the workflows, run by `validate.yml`.

### Changed

- A draft pull request runs no checks from `tests.yml`, `browser-tests.yml`, `build-checks.yml`
  or `image.yml`. Portals add `ready_for_review` to their `pull_request` types.
- `tests.yml` and `browser-tests.yml` start with a `Scope` job and skip the tests when only
  documentation changed or the change is a release. `Tests` and `Browser tests` still report.
- `auto-merge-dependabot.yml` cancels a superseded run on a pull request.

## [v0.1.1] - 2026-11-02

### Fixed

- The image workflow starts the portal with a backup key made for the run. FairDM 0.3 refuses to
  start in production without `BACKUP_PUBLIC_KEY`, so every portal on it failed this check.

## [v0.1.0] - 2026-10-19

### Added

- Reusable workflows for FairDM portals: `tests.yml`, `browser-tests.yml`, `build-checks.yml`,
  `image.yml`, `prepare-release.yml` and `tag-release.yml`. Each runs a portal on the base image and
  PostGIS versions declared by the FairDM it pins in `uv.lock`.
- An example portal in `tests/portal` that the `Validate` workflow runs through every portal
  workflow.
