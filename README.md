# PySXdb

[![Release](https://img.shields.io/github/v/release/mtouzot/PySXdb)](https://img.shields.io/github/v/release/mtouzot/PySXdb)
[![Build status](https://img.shields.io/github/actions/workflow/status/mtouzot/PySXdb/main.yml?branch=main)](https://github.com/mtouzot/PySXdb/actions/workflows/main.yml?query=branch%3Amain)
[![codecov](https://codecov.io/gh/mtouzot/PySXdb/branch/main/graph/badge.svg)](https://codecov.io/gh/mtouzot/PySXdb)
[![Commit activity](https://img.shields.io/github/commit-activity/m/mtouzot/PySXdb)](https://img.shields.io/github/commit-activity/m/mtouzot/PySXdb)
[![License](https://img.shields.io/github/license/mtouzot/PySXdb)](https://img.shields.io/github/license/mtouzot/PySXdb)

PySXdb is a Python library that allows users to scrape and retrieve information from the Playstation DataCenter.
It provides an easy-to-use interface for accessing various data points related to Playstation DataCenter, including PSX, PSX 2 and PSP game's serial number and region, languages, game features, screenshots, and more.

- **Github repository**: <https://github.com/mtouzot/PySXdb/>
- **Documentation** <https://mtouzot.github.io/PySXdb/>

## Getting started with your project

### 1. Create a New Repository

First, create a repository on GitHub with the same name as this project, and then run the following commands:

```bash
git init -b main
git add .
git commit -m "init commit"
git remote add origin git@github.com:mtouzot/PySXdb.git
git push -u origin main
```

### 2. Set Up Your Development Environment

This project uses [just](https://just.systems/) as its task runner, so [install it](https://just.systems/man/en/installation.html) to run `just` commands.

Then, install the environment and the pre-commit hooks with

```bash
just install
```

This will also generate your `uv.lock` file

### 3. Run the pre-commit hooks

Initially, the CI/CD pipeline might be failing due to formatting issues. To resolve this, the project uses [prek](https://prek.j178.dev/), a modern alternative to [pre-commit](https://pre-commit.com/), for code linting and formatting.

You can find a file `.pre-commit-config.yaml` with configurations at the root of the project.

#### Install `prek` to Run Automatically

`prek` is already part of the dependencies of the project. It has been installed with ``just install``.

From the project root, install the Git hook so that `prek` runs automatically before each commit:

```bash
uv run prek install -f
```

The `-f` flag forces the installation, in case there was already a `pre-commit` hook previously installed.

Now whenever you try to commit, for example with:

```bash
git commit
```

`prek` will check and format the code you are about to commit. If it modifies any files, add those files to Git again before committing.

#### Run `prek` Manually

You can also run `prek` manually on all files from the project root:

```bash
uv run prek run --all-files
```

To automatically fix formatting and linting issues and run
the quality checks, execute:

```bash
just qa
```

Run all configured Git hooks using [prek](https://prek.j178.dev/):

```bash
just hooks
```

If any hooks modify files, review the changes and run the
hooks again until all checks pass.

To perform additional checks, including documentation generation
and package validation, run:

```bash
just ci-full
```

### 4. Commit the changes

Review the changes made during the previous steps:

```bash
git status
git diff
```

Stage and commit your changes following the
[Conventional Commits](https://www.conventionalcommits.org/)
specification:

```bash
git add .
git commit -m "chore: configure development environment and fix formatting"
git push origin main
```

Alternatively, use [Commitizen](https://commitizen-tools.github.io/commitizen/)
to create a conventional commit interactively:

```bash
git add .
uv run cz commit
git push origin main
```

You are now ready to start developing PySXdb!

To display all available development commands, run:

```bash
just --list
```

### 5. Configure project integrations

The following services can be configured to automate package
publishing, documentation deployment, and code coverage reporting:

- [PyPI](https://pypi.org/) — Python package distribution.
- [GitHub Actions](https://github.com/mtouzot/PySXdb/actions) — Continuous integration and deployment.
- [Zensical](https://zensical.org/) — Documentation generation.
- [GitHub Pages](https://github.com/mtouzot/PySXdb/settings/pages) — Documentation hosting.
- [Codecov](https://app.codecov.io/gh/mtouzot/PySXdb) — Code coverage reporting and monitoring.

## Running tests

Run the test suite using the default Python version:

```bash
just test
```

Run the test suite using a specific Python version:

```bash
just python=3.13 test
```

Run the test suite against all supported Python versions:

```bash
just testall
```

To install all supported Python versions beforehand, run:

```bash
just python-install
```

Each Python version is tested in an isolated virtual environment
to preserve your local development environment.

## Code coverage

Generate code coverage reports:

```bash
just coverage
```

Coverage reports are available in the following formats:

- **Terminal** — Coverage summary and missing lines.
- **HTML** — Interactive report available at `htmlcov/index.html`.
- **XML** — Machine-readable report available at `coverage.xml`.

Coverage settings are defined in `pyproject.toml`.
Additional coverage requirements and pull request status checks
are configured in `codecov.yaml`.

## Documentation

The documentation is built using [Zensical](https://zensical.org/)
and [mkdocstrings](https://mkdocstrings.github.io/).

To serve the documentation locally with live reloading, run:

```bash
just docs-serve
```

The documentation will be available at
[http://localhost:8000](http://localhost:8000).

To build the documentation locally, run:

```bash
just docs-build
```

To verify that the documentation builds without warnings
or errors, run:

```bash
just docs-test
```

The published documentation is available at
[https://mtouzot.github.io/PySXdb/](https://mtouzot.github.io/PySXdb/).

## Releasing a new version

PySXdb follows [Semantic Versioning](https://semver.org/)
and the [Conventional Commits](https://www.conventionalcommits.org/)
specification.

### 1. Configure PyPI publishing

If the release workflow uses token-based authentication:

1. Create an API token in your [PyPI account](https://pypi.org/manage/account/).
2. Open the repository's [GitHub Actions secrets](https://github.com/mtouzot/PySXdb/settings/secrets/actions/new).
3. Add a new repository secret named `PYPI_TOKEN`.
4. Paste the API token into the secret value and save it.

Alternatively, configure
[PyPI Trusted Publishing](https://docs.pypi.org/trusted-publishers/)
to publish packages without storing long-lived API tokens.

### 2. Validate the release

Before creating a new release, ensure that all quality checks,
tests, documentation, and package validation checks pass:

```bash
just ci-full
just testall
just coverage
```

### 3. Build the package

Build the source distribution and wheel:

```bash
just build
```

To build and validate both distributions using Twine, run:

```bash
just check-build
```

The generated distributions are available in the `dist/` directory.

### 4. Create a GitHub release

1. Ensure that the project version in `pyproject.toml` is up to date.
2. Open the [GitHub release page](https://github.com/mtouzot/PySXdb/releases/new).
3. Create a new tag following the `vMAJOR.MINOR.PATCH` format.
4. Select the target branch or commit.
5. Generate or write the release notes.
6. Publish the release.

Example release tags:

- `v0.1.0`
- `v0.1.1`
- `v1.0.0`

If automated publishing is configured, the release workflow
will build and publish the package to PyPI.

### 5. Manual publishing

If automated publishing is unavailable, you can build,
validate, and upload the package manually using:

```bash
just build-and-publish
```

Alternatively, publish previously built distributions:

```bash
just publish
```

Make sure that your local PyPI credentials are configured
before publishing manually.

---

Repository initiated with [osprey-oss/cookiecutter-uv](https://github.com/osprey-oss/cookiecutter-uv).
