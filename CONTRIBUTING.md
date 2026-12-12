# Contributing to TrailForge

Thanks for wanting to improve TrailForge. This repository is a small, strict TypeScript monorepo. Pull requests that ignore the rules below may be closed without merge.

## Before you start

Open or claim an issue before any non-trivial pull request. Comment on the issue so it is clear you are working on it. A trivial change is a typo, a broken link, or a one-line correction that does not change behavior. Everything else needs an issue.

One focused change per pull request. Do not mix a bugfix, a refactor, and a new feature in the same branch.

Discuss new dependencies in the issue before adding them. Prefer the libraries already in `package.json`.

## Branch names

Use a lowercase, hyphenated branch:

```text
<type>/<short-description>
```

`type` is one of `feat`, `fix`, `docs`, `refactor`, `test`, or `chore`.

Examples: `fix/grounding-url-check`, `docs/deploy-healthcheck`.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional scope>): <subject>
```

Examples:

```text
fix(api): reject uncited opening hours
docs: correct Nominatim fallback note
```

Keep the subject in the imperative mood and under about 72 characters. One logical change per commit when you can.

## Local checks

Node.js 22 or newer. From a clean install:

```bash
npm ci
npm run typecheck
npm run lint
npm test
npm run build
```

All four scripts must pass before you ask for review. They are the same commands as `.github/workflows/ci.yml`.

Optional, when you touch the flows they cover:

```bash
npm run eval
npx playwright install chromium && npm run test:e2e
```

`npm run smoke:live` calls public Nominatim and Overpass. Do not add it to CI, and do not hammer those services.

## Product constraints

These are enforced in code. A change that breaks them will not be merged.

- Language-model calls stay in `apps/api`. Keys never ship to the browser.
- Validate external input and model output with the Zod schemas in `packages/shared`.
- OSM tag text is data. Pass it to the model as JSON inside a delimited data block.
- Published claims may use only the OSM facts provided. Route order is computed in code.
- Nominatim requests use a descriptive User-Agent, caching, timeouts, retry with backoff, and at most one request per second.
- The UI footer keeps the text `© OpenStreetMap contributors`.

## Secrets and personal data

Do not commit secrets, credentials, tokens, `.env` files, or personal data (phone numbers, personal email addresses, physical addresses, or private account details). `.env.example` files contain names and empty placeholders only.

If you find a committed secret, do not paste it into an issue. Follow [SECURITY.md](SECURITY.md).

## Generated code

You may use tools to draft a change. You must read and understand every line before opening the pull request. Bulk, unreviewed, generated dumps will be closed. Do not add files whose only purpose is agent instructions, private notes, or prompt dumps.

## Review

A maintainer reviews every pull request before it is merged. GitHub code owners are set in `.github/CODEOWNERS`. Approval from a maintainer is required; opening a green CI run is not a merge.

Maintainers may close pull requests that skip the issue, bundle unrelated changes, fail the local checks, add an undiscussed dependency, include secrets or personal data, or land unreviewed generated code.

## Conduct

Be respectful. [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) applies to issues, pull requests, and any other project space.
