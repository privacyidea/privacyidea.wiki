# Development Tools

## [pre-commit](https://pre-commit.com/)
Runs configurable checks before a local commit.

After installation (for example with [pipx](https://pipx.pypa.io/stable/)) run `pre-commit install` to install all the hooks for the local configuration.

My `.pre-commit-config.yaml`:
```
repos:
- repo: https://github.com/pre-commit/pre-commit-hooks
  rev: v5.0.0
  hooks:
  - id: no-commit-to-branch
    args: [-b, master, -p, branch-\d+\.\d+]
  - id: forbid-submodules
  - id: check-yaml
  - id: check-toml
  - id: trailing-whitespace
  - id: end-of-file-fixer
  - id: name-tests-test
    # This one fails when editing the `tests/base.py` or mock-files.
    args: [--pytest-test-first]

- repo: https://github.com/astral-sh/ruff-pre-commit
  # Ruff version.
  rev: v0.11.11
  hooks:
    # Run the linter.
    - id: ruff
    # Run the formatter. Not yet ready
#    - id: ruff-format

- repo: https://github.com/zizmorcore/zizmor-pre-commit
  # Zizmor version. Only useful when changing/adding GitHub workflows.
  rev: v1.8.0
  hooks:
    # Run the linter.
    - id: zizmor
```
I do not know how this interacts with IDEs since i usually commit from the shell.