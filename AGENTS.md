# Repository Guidelines

## Project Structure & Module Organization
- Core migration logic lives in `gpt_migrate/`.
- CLI entrypoint is `gpt_migrate/main.py`; workflow steps are in `gpt_migrate/steps/` (`setup.py`, `migrate.py`, `test.py`, `debug.py`).
- Prompt templates are stored under `gpt_migrate/prompts/` by purpose (`p1_guidelines` through `p4_output_formats`).
- Example source apps for migration benchmarks are in `benchmarks/*/source/` (for example, `benchmarks/flask-nodejs/source`).
- Runtime-generated output (target apps) is typically written to benchmark `target/` folders, which are gitignored.

## Build, Test, and Development Commands
- Install dependencies:
  - `pip install -r gpt_migrate/requirements.txt`
- Run the migration CLI (example target language):
  - `python gpt_migrate/main.py --targetlang nodejs`
- Run only one phase when iterating:
  - `python gpt_migrate/main.py --step setup|migrate|test`
- Validate against the benchmark source app (separate terminal):
  - `cd benchmarks/flask-nodejs/source && python app.py` (serves on port `5000`)
- Inspect migration container logs during debugging:
  - `docker logs gpt-migrate`

## Coding Style & Naming Conventions
- Use Python with 4-space indentation and PEP 8-style naming (`snake_case` for functions/variables, `PascalCase` for classes).
- Keep modules focused and aligned with the existing step-based architecture.
- Prefer explicit, readable function names (for example, `create_tests`, `debug_error`) over abbreviations.
- No formatter/linter config is currently enforced in-repo; match surrounding style and keep imports/order consistent with nearby files.

## Testing Guidelines
- This project generates and runs tests for migrated applications (see `gpt_migrate/steps/test.py`), primarily using Python `unittest` patterns.
- When validating changes, run the affected CLI step(s) and verify Docker build/test flow succeeds.
- If using source-app validation, pass `--sourceport <port>` (for benchmark apps, typically `5000`).

## Commit & Pull Request Guidelines
- Follow existing history style: brief, imperative, scope-focused commit subjects (for example, `add internal dependencies to migration prompt`).
- Keep commits logically grouped; avoid mixing unrelated refactors.
- PRs should include: goal, key implementation notes, reproduction/validation commands run, and linked issues when applicable.
- If behavior changes CLI flow or prompts, include before/after examples in the PR description.

## Security & Configuration Tips
- Set credentials via environment variables (for example, `OPENAI_API_KEY`); never commit secrets.
- Ensure Docker is running before setup/test phases, and review generated scripts/logs before executing manual debug actions.
