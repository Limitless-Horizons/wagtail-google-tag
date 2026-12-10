# Agents

Important context for AI coding agents working on this project.

## Project overview

Wagtail Google tag is a Django/Wagtail package. The source code is in `src/wagtail_google_tag/`, with tests in `tests/` and a demo Wagtail site in `demo/`.

This project was created from the [cookiecutter-wagtail-package](https://github.com/wagtail/cookiecutter-wagtail-package) template and follows the [Wagtail package maintenance guidelines](https://wagtail.org/package-guidelines/).

## Key commands

```sh
just help            # View all commands
just install         # Install Python and Node.js dependencies
just demo            # Run the demo Wagtail site (migrate + load data + runserver)
just test            # Run tests with pytest
just lint            # Run all linters (Ruff, pre-commit, Prettier, Stylelint)
just format          # Run all formatters (Ruff, Prettier)
just coverage        # Run tests with coverage report
just makemessages    # Extract messages for translation
just compilemessages # Compile translation message catalogs for use
```

## Quality assurance

- Python: Ruff for linting and formatting (`ruff.toml`), prek hooks (`prek.toml`).
- JavaScript/CSS/JSON/YAML: Prettier for formatting (`prettier.config.js`).
- CSS: Stylelint with `@wagtail/stylelint-config-wagtail` (`stylelint.config.mjs`).
- Tests: pytest with pytest-django. Test settings are in `src/wagtail_google_tag/test/settings.py`.
- CI: GitHub Actions in `.github/workflows/`.

Always run `just lint` and `just test` before considering work complete.

## Project layout

```
src/wagtail_google_tag/       # Package source code
src/wagtail_google_tag/test/  # Django test app with settings, URLs
tests/                     # Test modules (pytest)
demo/                      # Demo Wagtail site for development
docs/                      # Documentation (see below)
.github/workflows/         # CI: linting, tests, nightly builds, publishing
```

## Documentation

The README has the basics only: purpose, "Progress so far" (the list of key features, kept current), requirements, installation, and links. Everything else is in `docs/`, in the four kinds the Wagtail guidelines recommend:

```
docs/tutorial.md      # Learning by doing: from install to a first result
docs/how-to.md        # One task per section
docs/reference.md     # Settings, template tag, script API, HTML attributes, permissions
docs/explanation.md   # How it works and why
```

A change that a site's developer or editor would notice updates the file it belongs to, the README's Documentation list if a section is added, and "Progress so far" if it's a key feature. Each of the four is one file; a topic is a section in it, not a file of its own. Links from the README are full GitHub URLs, so they work on PyPI; links between the files in `docs/` are relative.

## Guidelines

- Follow [Semantic Versioning](https://semver.org/) for releases.
- Use [Keep a Changelog](https://keepachangelog.com/) format for CHANGELOG.md.
- CSS should follow the Wagtail stylelint config conventions.
- Refer to [CONTRIBUTING.md](CONTRIBUTING.md) for the full contribution workflow.
