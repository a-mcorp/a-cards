# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Template
## [{project-version}] - {YYYY-MM-DD}

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security
-->

## [1.0.0] - 2026-12-16

### Added
- 'A-Cards' composite action in `action.yml`: fetches the public statistics of a user and the owners in the layout from GitHub's GraphQL API, renders a profile dashboard - a grid of tiles - into one SVG per theme variant (light and dark), with the Profile, Stats and Languages tiles, and publishes the SVGs to a branch as a single commit when they change; long names and locations are shortened to fit their tile.
- Action inputs: the theme to render (`runtime_theme`), the API token (`cards_token`), the layout file (`cards_layout`), the output directory (`cards_staging_directory`) and the branch to publish to (`cards_branch`); the calling job needs `contents: write`.
- Data fetch and dashboard generator in `src/`, using Python's standard library only.
- Built-in themes in `themes/dashboard_themes.json`: 'dune', chosen by name (a 'savanna' alternative is kept unused); each theme is built from a shared base pair and one accent, with every chart colour a tone between the foreground, the accent and the background, mixed in OKLab.
- Examples in `examples/`: a layout and neutral sample data for local previews; example renders in `docs/`.
- `README.md` with the features, an example workflow, the inputs and the repository structure; planned features in `TO-DO.md`.
- Licence: GNU Affero General Public License v3.0 or later (`LICENSE`), with additional terms (attribution, name) in `NOTICE`.
- Repository setup based on 'A-Python-Template' 1.1.0: pull request, changelog and code owners templates, Python `.gitignore`, `pre-commit` hooks, and the `ruff` and `mypy` configuration in `pyproject.toml`, targeting Python 3.12.
