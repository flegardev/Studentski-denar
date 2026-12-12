# Študentski Denar

TypeScript modules for student budgeting, expense splitting and currency formatting.

[Source and usage](#development-and-verification) · [FlegarDev portfolio](https://flegardev-portfolio.vercel.app/)

## Project status

The repository contains calculation functions, hooks and reusable view components. Its validation suite checks budget totals and split arithmetic with deterministic inputs.

## Development and verification

Use Node.js 24 and the committed npm lockfile.

```sh
npm ci
npm audit --audit-level=high
npm run lint
npm run typecheck
npm test
npm run build
```

GitHub Actions runs the same checks on pull requests and changes to `main`.

## Architecture

- `src/types` validates inputs at the application boundary.
- `src/services` contains domain calculations independent of React.
- `src/hooks` and `src/components` connect those results to the interface.
- `tests` covers the calculations and their edge cases.

For a reproducible report, include the commit, Node version and command output. Use sample records and omit credentials.

[Security reporting](SECURITY.md)
