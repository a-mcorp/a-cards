<sup>This project has been generated using ['A-Python-Template' (APT)](https://github.com/a-mcorp/a-python-template).</sup>

# a-cards
Build a card for your profile.

## Metadata
- Name: 'a-cards'.
- Purpose: a GitHub Action that renders a profile dashboard from public GitHub statistics and publishes it to a branch, for use in a profile README.
- Format: composite action (Python, standard library only).
- License:
  - This project's license: [GNU Affero General Public License v3.0](LICENSE), with additional terms (attribution, name) in [NOTICE](NOTICE); Copyright © 2026 Mateusz Adamczyk (M.A.)

## Features
<table>
<tr>
<th colspan="2">Features</th>
</tr>
<tr>
<td colspan="2">

- three tiles: Profile (details and commits by hour), Stats (with the monthly contributions) and Languages (by commits and repositories),
- a light and a dark variant of every theme, for the visitor's GitHub theme,
- statistics across the user and any organisations listed in the layout (public repositories, forks excluded),
- publishing to a branch as a single commit, only when the cards change.

</td>
</tr>
<tr>
<th>Light variant</th>
<th>Dark variant</th>
</tr>
<tr>
<td align="center"><img src="docs/dashboard_dune_light.svg" alt="Light variant of the dashboard, rendered from sample data" width="480"></td>
<td align="center"><img src="docs/dashboard_dune_dark.svg" alt="Dark variant of the dashboard, rendered from sample data" width="480"></td>
</tr>
</table>

## Setup
<table>
<tr>
<th>Dependencies</th>
<th>Usage</th>
</tr>
<tr>
<td valign="top">

  - Version: __Python 3.12__ or later
  - Manager: none (standard library only)
  - Runner:
    - __git__ (for publishing)
    - both are present on GitHub's Ubuntu runners
  - Toolset:
    - [pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)
    - [pre-commit](https://github.com/pre-commit/pre-commit) (hooks)
      - [ruff](https://github.com/astral-sh/ruff)
      - [mypy](https://github.com/python/mypy)

</td>
<td valign="top">

  - action
    - referenced from a workflow, see [Workflow](#workflow)
  - local preview
    - `python3 src/dashboard_generate.py --layout examples/dashboard_layout.json --data examples/dashboard_data_sample.json --themes themes/dashboard_themes.json --theme dune --output preview`
  - local CI
    - `pre-commit run --all-files`

</td>
</tr>
</table>

### Workflow
```yaml
jobs:
  cards:
    runs-on: ubuntu-24.04
    permissions:
      contents: write # the action pushes the cards
    steps:
      - uses: actions/checkout@<sha>
        with:
          persist-credentials: false
      - uses: a-mcorp/a-cards@<sha> # v1.0.0
        with:
          runtime_theme: dune
          cards_token: ${{ secrets.GITHUB_TOKEN }}
          cards_layout: dashboard/dashboard_layout.json
          cards_staging_directory: cards
          cards_branch: cards
```

The cards are then shown in the profile README:
```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/<user>/<user>/cards/dashboard_dune_dark.svg">
  <img width="100%" alt="Profile dashboard" src="https://raw.githubusercontent.com/<user>/<user>/cards/dashboard_dune_light.svg">
</picture>
```

### Inputs
Every input is required.

| Input | Description |
|---|---|
| `runtime_theme` | the theme to render, as listed in [themes/dashboard_themes.json](themes/dashboard_themes.json) |
| `cards_token` | token for GitHub's API and the push; the built-in `GITHUB_TOKEN` is enough |
| `cards_layout` | path to the layout file in the calling repository: user, owners, time zone and tiles (see [examples/](examples/)) |
| `cards_staging_directory` | directory for the data file and the SVGs |
| `cards_branch` | branch to publish to; it is replaced on every change, so it must hold nothing else |

### Repository structure
```
.
├── .github
│   ├── CHANGELOG_TEMPLATE         # Template for CHANGELOG.md
│   ├── CODEOWNERS_TEMPLATE        # Template for CODEOWNERS
│   ├── PULL_REQUEST_TEMPLATE      # Additional pull request templates
│   ├── CODEOWNERS                 # Code owners
│   └── pull_request_template.md   # Default pull request template
├── docs                           # Example renders from the sample data
├── examples                       # Example layout and sample data
├── src                            # Data fetch and dashboard generator
├── themes                         # Built-in themes
├── .pre-commit-config.yaml        # pre-commit hooks (local CI)
├── CHANGELOG.md                   # Project changelog
├── LICENSE                        # Project license
├── NOTICE                         # Additional licence terms
├── TO-DO.md                       # Planned features
├── action.yml                     # Action interface and steps
├── pyproject.toml                 # Tool configuration
└── README.md                      # Project documentation
```
