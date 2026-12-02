# Repository Rules: .github

## Public Repository Hygiene

- This repository is intentionally public (hosts `docs/code-review-legend.md`, reusable workflows, and default community health templates).
- Keep secrets, personal Notion URLs, and private or employer repository links out of tracked files, commit messages, and PR bodies.
- Keep CI on GitHub-hosted `ubuntu-latest`; never register a self-hosted runner on this repository.
- Issues and Wiki are disabled to avoid untrusted public issue input; track tasks for this repository in the maintainer's private issue tracker.

## Standard Tooling Conventions

Follow the machine-wide tooling standards unless this repository specifies an explicit override:

- **Universal Baseline**: Respect `.editorconfig` (UTF-8, LF, 2-space indent default, 4-space indent for Python, trim trailing whitespace).
- **Python**: Use **Ruff** for formatting and linting (`[tool.ruff]` in `pyproject.toml` or `ruff.toml`) and Astral's `ruff-pre-commit` in `.pre-commit-config.yaml`. Use **Mypy** for static typing.
- **JavaScript / TypeScript / Web**: Use **Prettier** for formatting (`.prettierrc`) and **ESLint** for diagnostics (`.eslintrc.js` or `eslint.config.js`).
- **Shell**: Use **ShellCheck** for linting and **shfmt** for formatting.
- **Separation of Concerns**: Editor settings define IDE behavior; repository configs govern project style and CI verification. Local commands (`make lint`, `make format`, pre-commit hooks) must match CI checks.
