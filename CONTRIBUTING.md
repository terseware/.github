# Contributing to TerseWare

Thanks for your interest. Here's how to contribute effectively.

## Quick Start

1. Fork the repo
2. Create a branch: `git checkout -b feat/your-feature`
3. Make your changes
4. Commit using [Conventional Commits](#commit-convention)
5. Open a PR

## Commit Convention

We use [Conventional Commits](https://www.conventionalcommits.org/). This enables automated changelogs and semantic versioning.

```
feat: add keyboard navigation to dropdown
fix: resolve focus trap on modal close
docs: update API reference for Button
chore: bump TypeScript to 5.9
```

**Types:** `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`

Include `BREAKING CHANGE:` in the commit body for breaking changes.

## Pull Requests

- One PR per change. Keep it focused.
- Write a clear title describing *what* changed.
- Fill out the PR template — it asks the right questions.
- Ensure CI passes before requesting review.
- Link related issues using `Closes #123`.

## Code Standards

- **TypeScript strict mode** — no `any`, prefer type inference
- **Tests required** — for bug fixes and new features
- **Accessibility** — WCAG AA minimum, all axe checks must pass
- **Lint and format** — run `nx lint` and `nx format` before committing

## Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/platform.git
cd platform

# Install dependencies
pnpm install

# Build all packages
pnpm nx run-many -t build

# Run tests
pnpm nx run-many -t test

# Lint
pnpm nx run-many -t lint
```

## Issues

### Bug Reports
Use the bug report template. Include:
- What happened vs. what you expected
- Steps to reproduce
- Version numbers

### Feature Requests
Use the feature request template. Describe:
- The problem you're solving
- Your proposed solution
- Alternatives you've considered

## First Time?

Look for issues labeled [`good first issue`](https://github.com/terseware/platform/labels/good%20first%20issue). These have clear descriptions and are scoped for newcomers.

## Questions?

Open a [Discussion](https://github.com/orgs/terseware/discussions). We're happy to help.

---

By contributing, you agree to our [Code of Conduct](CODE_OF_CONDUCT.md).
