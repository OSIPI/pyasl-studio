# Contributing to PyASL Studio

Thank you for your interest in contributing to PyASL Studio! This project is part of the **Open Science Initiative for Perfusion Imaging (OSIPI)** and was developed during **Google Summer of Code (GSoC)**.

## Getting Started

1. **Fork** the repository
2. **Clone** your fork: `git clone https://github.com/YOUR_USERNAME/pyasl-studio.git`
3. **Create a branch**: `git checkout -b feature/your-feature-name`
4. **Install dependencies**: `pip install -e ".[dev]"`
5. **Make your changes**
6. **Run tests**: `pytest tests/`
7. **Run linting**: `ruff check . && black --check .`
8. **Commit** with a clear message
9. **Push** and open a **Pull Request**

## Development Setup

```bash
# Clone the repo
git clone https://github.com/OSIPI/pyasl-studio.git
cd pyasl-studio

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate  # Windows

# Install in development mode with dev dependencies
pip install -e ".[dev]"

# Run tests
pytest tests/

# Run linting
ruff check .
black --check .
```

## Dependency Updates (Dependabot)

This repository uses **Dependabot** for automated dependency updates. The configuration is in `.github/dependabot.yml`.

### How It Works

- **Weekly checks** (Mondays) for Python, GitHub Actions, and Docker dependencies
- **Grouped updates** to reduce PR noise:
  - `numpy-stack`: numpy, scipy, scikit-*, pandas, matplotlib
  - `ml-frameworks`: tensorflow*
  - `dev-tools`: pytest, ruff, black, pydantic, pyyaml
- **Auto-merge** for patch/minor updates that pass CI
- **Manual review** required for major version updates

### Reviewing Dependabot PRs

When a Dependabot PR is opened:

1. **Check CI status** — all checks must pass
2. **Review changelog** — look for breaking changes
3. **Test locally** if uncertain:
   ```bash
   git fetch origin pull/PR_NUMBER/head:dependabot-test
   git checkout dependabot-test
   pip install -e ".[dev]"
   pytest tests/
   ```
4. **Merge** if safe, or **request changes** if breaking

### Handling Major Updates

For semver-major updates (e.g., `numpy 1.x → 2.x`):
- Dependabot will **not** auto-merge
- Maintainers must **manually review** and test
- Update any incompatible code
- Consider pinning to last compatible version if needed

## Code Style

- **Formatter**: Black (line length 88)
- **Linter**: Ruff (with standard rules)
- **Type hints**: Encouraged but not strictly required
- **Docstrings**: NumPy style for public APIs

## Commit Messages

Follow conventional commits:
```
type(scope): short description

Longer description if needed.

Fixes #ISSUE_NUMBER
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `deps`

## Pull Request Process

1. **Fill out the PR template** (if available)
2. **Link related issues** (e.g., `Fixes #123`)
3. **Ensure CI passes** on all platforms
4. **Request review** from maintainers
5. **Address feedback** promptly
6. **Squash and merge** when approved

## Reporting Issues

- Use **GitHub Issues** for bugs and feature requests
- Include **reproduction steps** for bugs
- Tag with appropriate labels
- Check existing issues first

## Community

- **Slack**: [Join OSIPI Slack](https://join.slack.com/t/osipi/shared_invite/zt-3scjf82ye-3znPWPctl52L2C4OdwQoYw)
- **Email**: ismrmosipi@gmail.com
- **GSoC**: This project participates in Google Summer of Code

## License

By contributing, you agree that your contributions will be licensed under the **Apache License 2.0** (see `LICENSE` file).

---

*This guide is a living document — feel free to suggest improvements via PR!*