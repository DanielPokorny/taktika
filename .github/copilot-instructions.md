# Copilot instructions

## Repository workflow

- This checkout is currently an OpenSpec scaffold. Treat `openspec/config.yaml` as the workflow configuration; it selects the `spec-driven` schema.
- Keep OpenSpec artifacts in their established locations: active specifications under `openspec/specs/`, active changes under `openspec/changes/`, and completed changes under `openspec/changes/archive/`.
- The OpenSpec configuration is intentionally minimal. Do not add project context or per-artifact rules unless the repository gains a requirement that cannot be inferred from its files.
- Inspect the relevant OpenSpec specification and change artifacts before editing implementation or planning files. Keep proposals, designs, specs, and tasks internally consistent.

## Python project baseline

- The project baseline is a Python package named `taktika`, targeting Python 3.13 or newer and managed with `uv`.
- The package entry point is `taktika:main`, exposed by the `taktika` command. The package source belongs under `src/taktika/`.
- Runtime dependencies are declared in `pyproject.toml`; keep `uv.lock` synchronized with dependency changes. Build packaging uses `uv_build`.
- The current checkout does not contain application source, tests, lint configuration, or CI workflows. If those are restored or added, update this file with their authoritative commands rather than assuming a tool.

## Commands

From the repository root:

```bash
# Create/update the uv environment from the lockfile
uv sync

# Run the package entry point
uv run taktika

# Build the distribution
uv build
```

No test suite or test runner is currently configured, so there is no repository-supported full-test or single-test command. No linter or formatter is configured.
