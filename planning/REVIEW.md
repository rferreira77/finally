# Review of changes since the last commit

## Findings

### High: local `.env` loading is specified but has no dependency or implementation path

`planning/PLAN.md` now says local `uv run` loads the repository-root `.env` through `python-dotenv`, and `README.md` tells developers to put variables there. The current backend factory only reads `os.environ`, and `backend/pyproject.toml` does not declare `python-dotenv`. As written, setting `MASSIVE_API_KEY` only in `.env` will still select the simulator in local development. Either add and wire the dotenv loading during backend startup, or document that developers must export variables themselves. Keep the Docker `--env-file` behavior separate, since Docker injects those variables itself.

### Medium: the API validation status code conflicts with FastAPI defaults

The new API conventions promise HTTP 400 for validation errors. FastAPI request model and parameter validation normally returns HTTP 422 unless the app installs a custom validation exception handler. Since the app and routers do not exist yet, this needs to be an explicit implementation requirement or the documented contract should use 422 for schema validation and reserve 400 for business-rule failures.

### Medium: adding an unpriced ticker as part of a buy can leave a side effect after trade failure

The new trade rules say a buy adds an absent ticker to the watchlist before checking for a cached price or sufficient cash. A rejected trade can therefore still change the watchlist. The chat section says each action is independent, but does not state whether this implicit watchlist change is rolled back when its associated trade fails. Define the outcome and make the UI response expose it; ideally perform the watchlist addition and trade validation/write as one transaction when they are one user action.

### Low: “Node 24 (current LTS)” is a time-sensitive build requirement

The Docker plan labels Node 24 as the current LTS. That label will become stale as Node releases move through LTS, and it is unnecessary in a durable build specification. Pin the intended major version without the “current” claim, or state that the Docker build should use the supported LTS version at implementation time.

## Review notes

- The README’s `uv sync --extra dev` matches the optional `dev` extra in `backend/pyproject.toml`.
- The README correctly labels the start/stop scripts as planned; those files are not present yet.
- The new `.claude/settings.json` content is valid JSON, though the `hooks` key has inconsistent indentation.
