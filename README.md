# WsprryPi Documentation

The [WsprryPi handbook](https://pidocs.wsprrypi.net/) is written in Markdown, built with Sphinx, and hosted on Read the Docs (RTD).

Browse the other project manuals at the [documentation nexus](https://docs.wsprrypi.net/).

## RTD Documentation Labels

Read the Docs builds three versions automatically:

- `stable`: Documentation for the latest release.
- `latest`: Documentation from the default branch (`main`). It can include changes made after the latest release.
- `devel`: Documentation developed alongside the corresponding code on the `devel` branch.

## Legacy `/en/` URL compatibility

Read the Docs serves this project at `/<version>/<page>`. Preserve the following project-level rules in [Settings → Redirects](https://app.readthedocs.org/dashboard/wsprry-pi/redirects/) so existing English documentation links continue to work:

| Type | From URL | To URL |
| --- | --- | --- |
| Exact Redirect | `/en` | `https://wsprry-pi.readthedocs.io/` |
| Exact Redirect | `/en/*` | `https://wsprry-pi.readthedocs.io/:splat` |

The targets use the original Read the Docs hostname, which redirects to the canonical custom domain `pidocs.wsprrypi.net`. Both rules must be enabled, use **302 — Temporary Redirect**, and have **Force redirect** disabled. Read the Docs stores these rules in the project settings independently of Sphinx output and the build configuration in `readthedocs.yaml`; normal documentation builds preserve them. Retain or restore these settings when recreating the hosting project or changing its URL scheme.

The wildcard preserves the requested version, page path, query parameters, and section anchor, including links to stylesheets, scripts, images, and page sources. The `/en` shorthand follows the project's current default version. After changing hosting settings, check `/en`, `/en/stable/`, `/en/latest/`, `/en/devel/`, and `/en/v4.0.0-beta.1/Install/beta1.html`, plus a search query and static assets. See the [Read the Docs redirect reference](https://docs.readthedocs.com/platform/stable/user-defined-redirects.html) for wildcard behavior.

## Working with the Docs

From the repository root, source the setup helper in Bash. On first use, it creates the virtual environment in `docs/.venv` and installs the documentation dependencies. On Debian systems, install `python3-venv` first if needed.

```bash
source ./create_venv.sh
```

Build the handbook from the repository root:

```bash
source docs/.venv/bin/activate
python -m sphinx -b html docs docs/_build/html
```

Open `docs/_build/html/index.html` to read the local build.

## Pico and Fleet operator documentation

The normal build includes Pico connections, USB firmware updates, fleet scheduling, recovery, command-line options, and configuration references. No Pico-specific build flag is required, including on Read the Docs.

These topics are written for a WsprryPi operator adding Pico outputs and managing a fleet. Start with [Add a WsprryPico](docs/Install/pico.md). For a first Pico station, [start with standalone operation](docs/Install/pico.md#start-with-standalone-operation) to learn the Pico's local capabilities before introducing Fleet control. The [WsprryPico operator manual](https://picodocs.wsprrypi.net/en/devel/) covers standalone use, initial firmware installation, Pico browser controls, hardware limits, and device recovery. Its [engineering guide](https://github.com/WsprryPi/WsprryPico/blob/devel/engineering/development/README.md) covers Pico architecture, protocols, and implementation details.

Keep Pi connection, Fleet, host scheduling, CLI/INI, and Pi-managed update instructions here. Link to the Pico manual for device-side procedures instead of duplicating them. Both manuals link back to the relevant task in the other.

## Automatic handbook validation

The **Handbook validation** GitHub Actions workflow runs for pushes to `devel` and pull requests targeting `devel`. It uses Python 3.11, matching `readthedocs.yaml`, and installs `docs/requirements.txt` into a fresh `docs/.venv`. It runs the Sphinx extension tests and builds the complete HTML handbook from scratch. Unresolved references, missing images, and other Sphinx warnings fail validation.

Run the same checks locally from the repository root:

```bash
source docs/.venv/bin/activate
python -m pip check
python -m unittest discover -s tests -p 'test_*.py' -v
python -m sphinx -E -a -b html -n -W --keep-going docs docs/_build/html
```

Results appear in the commit and pull-request checks and in the repository's [Actions tab](https://github.com/WsprryPi/WsprryPi-Docs/actions/workflows/handbook.yml). This workflow validates HTML and local documentation references; it does not probe external websites or publish the handbook. Read the Docs hosting remains separate.

Omit commit-message directives such as `[skip ci]` when validation is required. [GitHub suppresses push and pull-request workflows](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/skip-workflow-runs) for commits containing those directives.
