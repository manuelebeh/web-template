# ADR 0002: TypeScript for the client

- **Status**: Accepted
- **Date**: 2026-01-13
- **Deciders**: web-template maintainers

## Context

web-template is a Vite + React SPA meant to be forked and extended. Contributors need compile-time feedback, safer refactors, and readable public APIs for components, hooks, and stores.

Plain JavaScript would lower the barrier slightly but would push many defects to runtime and weaken IDE support across forks.

## Decision

Use **TypeScript** for all application source under `src/`, with project references via the repo `tsconfig*.json` files and `tsc -b` as part of the production build.

Prefer explicit props/state types at module boundaries (components, hooks, Zustand stores). Share utility types only when reuse is real, not speculative.

## Consequences

**Positive**

- Catch many contract mistakes before runtime
- Better autocomplete and safer renames
- Self-documenting component and store APIs

**Negative / risks**

- Slightly higher onboarding cost for JS-only contributors
- Extra build step (`tsc -b` alongside Vite)

**Follow-ups**

- Keep patterns documented in [`docs/engineering/typescript-patterns.md`](../../engineering/typescript-patterns.md)
