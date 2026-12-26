 # Contributing

Thank you for helping. Please follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Workflow
1. Open or choose an issue.
2. Fork the repository and create a branch from `main`.
3. Commit, push and open a pull request (PR) into `main`.

## Branch naming
Format: `type/issue-number-short-description`, in lowercase with hyphens.

| Type | Example |
|---|---|
| feature | `feature/12-live-bus-map` |
| fix | `fix/18-eta-error` |
| docs | `docs/20-api-guide` |
| chore | `chore/25-update-ci` |

## Conventional Commits
Format: `type(optional-scope): description`

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`.

Examples:
- `feat(api): add shuttle location endpoint`
- `fix(mobile): correct arrival time display`

Mark breaking changes with `!`, for example `feat(api)!: rename route fields`.

## PR criteria
A PR is merged only if it:
- links an issue (`Closes #12`)
- does one thing and explains what changed and why
- uses Conventional Commits
- passes all tests and checks, and adds tests for new behaviour
- updates documentation where needed
- contains no passwords, keys or personal location data
- has at least one maintainer approval

## Licensing of contributions
Contributions are released under AGPLv3. Because the project also plans commercial licensing, contributors must accept a Contributor License Agreement (CLA) before their first merge. You keep your copyright and grant the maintainer the right to distribute your work under both licenses. The CLA text will be published before external code is accepted.
