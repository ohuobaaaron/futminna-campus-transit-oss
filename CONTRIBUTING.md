# Contributing to FUTMinna Campus Transit OSS

Thank you for your interest in improving campus transit at FUTMinna! Please follow these guidelines when contributing.

## Branch Naming Convention
Create a new branch from `main` for every change using one of these prefixes:
- `feat/<short-description>` — New features (e.g., `feat/live-gps-polling`)
- `fix/<short-description>` — Bug fixes (e.g., `fix/route-eta-calculation`)
- `docs/<short-description>` — Documentation updates (e.g., `docs/api-setup-guide`)
- `chore/<short-description>` — Maintenance or config changes

## Commit Message Format
We follow **Conventional Commits**:
`<type>(<scope>): <short summary>`

Examples:
- `feat(api): add shuttle arrival endpoint`
- `fix(mobile): prevent crash when GPS is disabled`
- `docs(readme): update local setup instructions`

## Pull Request (PR) Process
1. Ensure your branch is up to date with `main`.
2. Fill out the PR description clearly, referencing any related issue (e.g., `Closes #12`).
3. Include screenshots or test logs for UI or API changes.
4. Make sure your code passes basic linting and has no broken links or syntax errors before requesting review.

