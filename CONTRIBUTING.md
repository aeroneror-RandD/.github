# Contributing

These guidelines apply to repositories under **Aeronero R&D** unless a repository defines its own `CONTRIBUTING.md`.

## Workflow

1. Create a branch from the repository's default branch using a clear name (for example, `fix/sensor-timeout` or `feat/telemetry-export`).
2. Keep changes focused on a single issue or feature. Avoid unrelated formatting or structural changes.
3. Follow the conventions, linter rules, and directory structure already established in the target repository.
4. Verify your changes locally (build, type-check, and tests where applicable) before opening a pull request.
5. Open a pull request describing what changed, why it changed, and how it was tested.

## Security & Credentials

- Never commit `.env` files, API keys, tokens, passwords, certificates, private endpoints, or device identifiers.
- If a repository requires environment variables, document the variable names in `.env.example` without real values.
