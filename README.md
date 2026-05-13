# Python Boilerplate

![PyPI version](https://img.shields.io/pypi/v/Python-Boilerplate.svg)

Python Boilerplate contains all the boilerplate you need to create a Python package.

* [GitHub](https://github.com/camilol1021/Python-Boilerplate/) | [PyPI](https://pypi.org/project/Python-Boilerplate/) | [Documentation](https://camilol1021.github.io/Python-Boilerplate/)
* Created by [test copy](https://audrey.feldroy.com/) | GitHub [@camilol1021](https://github.com/camilol1021) | PyPI [@camilol1021](https://pypi.org/user/camilol1021/)
* MIT License

## Features

* TODO

## Documentation

Documentation is built with [Zensical](https://zensical.org/) and deployed to GitHub Pages.

* **Live site:** https://camilol1021.github.io/Python-Boilerplate/
* **Preview locally:** `just docs-serve` (serves at http://localhost:8000)
* **Build:** `just docs-build`

API documentation is auto-generated from docstrings using [mkdocstrings](https://mkdocstrings.github.io/).

Docs deploy automatically on push to `main` via GitHub Actions. To enable this, go to your repo's Settings > Pages and set the source to **GitHub Actions**.

## Development

To set up for local development:

```bash
# Clone your fork
git clone git@github.com:your_username/Python-Boilerplate.git
cd Python-Boilerplate

# Install in editable mode with live updates
uv tool install --editable .
```

This installs the CLI globally but with live updates - any changes you make to the source code are immediately available when you run `python_boilerplate`.

Run tests:

```bash
uv run pytest
```

Run quality checks (format, lint, type check, test):

```bash
just qa
```

## Author

Python Boilerplate was created in 2026 by test copy.

Built with [Cookiecutter](https://github.com/cookiecutter/cookiecutter) and the [audreyfeldroy/cookiecutter-pypackage](https://github.com/audreyfeldroy/cookiecutter-pypackage) project template.
