# Contributing

Contributions are welcome: bug fixes, tournament-workflow improvements, accessibility, documentation, tests and ideas.

- **[CONTRIBUTING.md](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/CONTRIBUTING.md)** — how to set up, make a change and open a pull request.
- **[AGENTS.md](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/AGENTS.md)** — engineering principles for humans and AI coding agents alike: local-first computation, tournament-domain integrity, fairness and reproducibility, Firebase security, testing and documentation expectations.
- **[CODE_OF_CONDUCT.md](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/CODE_OF_CONDUCT.md)**
- **[SECURITY.md](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/SECURITY.md)** — report vulnerabilities privately via GitHub's *Report a vulnerability*, never in a public issue.

## In short

1. Open an issue first for substantial changes.
2. Branch from `beta` (where development is integrated) and open the pull request against it; keep the change focused.
3. Add or update tests for behaviour changes — especially draws, standings, breaks, ballots and CSV handling.
4. Run `npm test` and `npm run build` (CI also runs lint and `tsc --noEmit`).
5. Update documentation (repository `docs/` and this wiki) when behaviour, settings or setup change.
6. Describe the problem, the solution, test results and any data/migration implications in the PR.

Contributions are distributed under **AGPL-3.0-or-later**.

## Improving this wiki

The wiki is a separate git repository: `https://github.com/The-Studio-of-Sadiq/crabbytab.wiki.git`. Describe only implemented behaviour, mark limitations and planned work clearly, and link to the code or `docs/` for algorithm details.
