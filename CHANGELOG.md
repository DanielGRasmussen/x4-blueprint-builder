# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Note:** created 2026-12-28 during an app audit and backfilled from
> `git log`. The repo has no git tags; the current version (2.0.2) is the
> one in `package.json`. Entries below summarise the history, newest first.

## [Unreleased]

## [2.0.2] (backfilled)

### Fixed

- The app not working after a page reload, and GitHub Pages base/public URL
  problems that broke the deployed site (2025-08-19/20).

### Changed

- Full overhaul of the app (2025-08-14); version bumped to 2.0.2.
- Swapped to the Blueprint Editor with multiple tabs supported
  (2025-08-01).

### Added

- Efficiency work: removed an O(n^3) segment; kept the scroll distance from
  the bottom while adding to the build order (2025-07-30).
- Initial commit, GitHub Actions badge in the README (2025-07-30).
