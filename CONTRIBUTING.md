# Contributing

Thanks for your interest in contributing. Bug reports, feature requests and pull requests are all welcome. For a large change, please open an issue first so we can agree on the approach before you spend time on it.

## Setup

You need:

- Node.js 20 (the version CI uses)
- npm

Then install the dependencies:

```sh
npm install
```

The repository does not commit a lockfile (`.npmrc` sets `package-lock=false`), so installs can pick up newer versions within the ranges in `package.json`.

## Development commands

All tasks are defined in [gulpfile.js](gulpfile.js) and run through npm scripts.

| Command | What it does |
| --- | --- |
| `npm run lint` | Lints the JavaScript and TypeScript sources with ESLint. |
| `npm run build` | Cleans `dist/`, lints, then builds the plugin with Rollup. |
| `npm test` | Cleans, lints, builds, then runs the Jasmine specs in `test/`. |
| `npm run tdd` | Runs the same steps as `npm test`, then reruns the specs whenever a file in `src/` or `test/` changes. |
| `npm run watch` | Rebuilds `dist/` whenever a file in `src/` changes. |

Run `npm test` before you open a pull request. CI runs the same steps.

## Commit and pull request titles

Pull request titles must follow [Conventional Commits](https://www.conventionalcommits.org/). A check named "Lint PR" validates the title. Common types:

- `fix:` for a bug fix (released as a patch version)
- `feat:` for a new feature (released as a minor version)
- `chore:`, `docs:`, `test:` and `refactor:` for changes that do not affect users

Use the imperative mood in the description, for example `fix: remove glob dependency`.

## Releases

Releases are made from `master` by the release workflow, which runs semantic-release. It uses the Conventional Commits rules above to choose the next version, so you don't need to change the version in `package.json` yourself.

## Pull requests

1. Fork the repository and create a branch from `master`.
2. Make your change, and add or update specs in `test/` for it.
3. Run `npm test` and check that it passes.
4. Open a pull request with a Conventional Commits title and a short description of what changed and why.
