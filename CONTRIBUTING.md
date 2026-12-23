# Contributing to Argus

Thanks for contributing! Please read this before starting any task.

## Getting started

1. Install [uv](https://docs.astral.sh/uv/) (Mac: `brew install uv`).
2. Clone the repo and set up the environment:

```bash
git clone https://github.com/joze-Lee/argus.git
cd argus
uv sync
source .venv/bin/activate   # Windows: .venv\Scripts\activate
```

3. Check it worked: `python --version` should show Python 3.12.

## Branch naming

Create a new branch for every task. Use a prefix, then a short description with hyphens:

| Prefix | Use for | Example |
|---|---|---|
| `feature/` | New functionality | `feature/data-cleaning` |
| `fix/` | Bug fixes | `fix/duplicate-filter` |
| `docs/` | Documentation | `docs/update-readme` |
| `test/` | Adding or updating tests | `test/cleaning-script` |
| `chore/` | Setup, config, dependencies | `chore/add-pytest` |

## Workflow

1. Always start from the latest `main`:

```bash
git checkout main
git pull
git checkout -b feature/your-task-name
```

2. Keep commits small and focused. Write messages that say what changed, e.g. `Add duplicate removal to cleaning script`.
3. Add new packages with `uv add <package>` (never `pip install`), and commit the updated `pyproject.toml` and `uv.lock`.
4. Push your branch: `git push -u origin feature/your-task-name`

## Pull requests

- Every change goes through a pull request. Nobody pushes directly to `main`.
- Your PR description must explain **what** changed and **why**.
- Keep PRs small: one task per PR.
- Make sure your code runs before opening the PR.

## Review and merging

- Joseph reviews every PR. At least one approval is required before merging.
- If changes are requested, push new commits to the same branch; the PR updates automatically.
- PRs are merged with **Squash and merge**, and the branch is deleted afterwards.

## AI usage rule

- You may use AI tools to **explain** concepts, documentation and error messages.
- You must **not** use AI to write code that you commit.
- You must be able to explain every line of your code during review.

## Never commit

- `.venv/` (virtual environment)
- `data/` (datasets)
- API keys, passwords, tokens or `.env` files

If you're unsure about anything, ask before starting.