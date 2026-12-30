# Contributing to Coconut-Agent

Thank you for helping improve Coconut-Agent. This repository is intentionally lightweight and **specification-first**—contributions should strengthen clarity, portability, and verifiability without introducing an unnecessary runtime application.

## Scope

In scope:
- Refinements to the Coconut workflow lifecycle and stage contracts in [`docs/`](docs/)
- Improvements to prompt templates in [`prompts/`](prompts/)
- Fixes and extensions to [`schemas/workflow-state.schema.json`](schemas/workflow-state.schema.json) and [`examples/`](examples/)
- Configuration defaults and documentation in [`config/`](config/)
- Validation checks in [`.github/workflows/`](.github/workflows/)

Out of scope (unless explicitly agreed in an issue first):
- Full web/desktop/mobile applications, dashboards, or vendor-locked SDK runtimes
- Speculative claims, unverified benchmarks, or hardcoded model credentials

## Workflow

1. Fork or create a branch from `main`.
2. Keep each change small and focused on one concern.
3. Update related documentation, prompts, examples, and schema definitions together so they never drift out of sync.
4. Run the local validation commands listed in [`README.md`](README.md#validating-locally).
5. Open a pull request describing what changed, why, and how it was checked.

## Style Conventions

- Write all documentation, prompts, comments, and commit messages in clear English.
- Prefer direct, concise prose over marketing language.
- Use two-space indentation for JSON and YAML, UTF-8 encoding, and a trailing newline in every file (see [`.editorconfig`](.editorconfig)).
- Use relative links between repository files.
- Never commit secrets, API keys, tokens, or personal environment files.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
