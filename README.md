# SHarLe — Spec-Harness-Learning

[![PyPI version](https://img.shields.io/pypi/v/sharle.svg)](https://pypi.org/project/sharle/)
[![Python versions](https://img.shields.io/pypi/pyversions/sharle.svg)](https://pypi.org/project/sharle/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**SHarLe** (*Spec-Harness-Learning*) is a Python framework for spec-driven,
harness-based learning with large language models.

> 🚧 Early development — APIs are unstable.

## Install

```bash
pip install sharle
```

## Quickstart

```python
import sharle

print(sharle.__version__)
```

## Development

This project uses [`uv`](https://docs.astral.sh/uv/) for environment management.

```bash
# create env and install with dev extras
uv sync --extra dev

# run tests
uv run pytest

# lint & format
uv run ruff check .
uv run ruff format .

# type-check
uv run mypy
```

### Building & publishing

```bash
uv run python -m build
uv run twine check dist/*
uv run twine upload dist/*
```

## License

MIT © Maxime Rivest
