# Shared ruff configuration

## Usage

This repository is intended to be installed as a Python package via the following dependency specifier:

    "ruff-config-ivasilev @ git+https://github.com/v--/ruff-config-ivasilev.git@v{ruff-version}.post{config-revision}"

After installing, the file `ruff.ivasilev.toml` should be placed into a `shared/ruff` directory by the package manager.

> [!NOTE]
> This "package" is built using [`uv`](https://docs.astral.sh/uv/), however using [hatchling](https://hatchling.readthedocs.io/en/latest/) is just as simple; see [commit 442b14d](https://github.com/v--/ruff-config-ivasilev/commit/442b14d90a15cd329fd1402e9b792c688fd405c8).

## Motivation

The linter [ruff](https://docs.astral.sh/ruff/) is quite convenient, however it suffers from some defects. It does not support custom presets (unlike, for instance, [eslint](https://eslint.org/)) and only has a fixed default preset (see [this discussion](https://github.com/astral-sh/ruff/discussions/3363)). This preset used to be minimal; ruff 0.16 has enabled more rules by default (see [the release notes](https://astral.sh/blog/ruff-v0.16.0)), but the rule list is still fixed.

Moreover, ruff cannot be extended with plugins (unlike [flake8](https://flake8.pycqa.org/en/latest/)).

I used to enable all rules (the "ALL" preset), but that turned out to be flaky with version updates. So I cherry-picked some useful rule groups and shared them here. Enabling an entire rule group like `S` or `RUF` is still flaky, but hasn't caused me issues yet.
