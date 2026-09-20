# ADR 0003: Zustand for client state

- **Status**: Accepted
- **Date**: 2026-01-13
- **Deciders**: web-template maintainers

## Context

The SPA needs shared client state beyond local `useState` (counters, session-like UI state, feature flags, etc.) without pulling in a heavy framework.

Alternatives considered informally: React Context alone (awkward for frequent updates), Redux Toolkit (more boilerplate than a template needs), and Zustand (small API, already used in-tree).

## Decision

Use **Zustand** as the default library for **shared client state**, with the **Immer** middleware when updates are clearer as mutations.

- Stores live under `src/store/`
- Local-only UI state stays in component state or small hooks under `src/hooks/`
- Example: `useCounterStore` in `src/store/counter.ts`

Server/cache state (when a backend exists) should use a dedicated data library or thin service layer later; do not force all remote data through Zustand by default.

## Consequences

**Positive**

- Minimal boilerplate for template examples
- Easy to teach and fork
- Works well with TypeScript

**Negative / risks**

- Overusing global stores for purely local UI state
- Mixing remote cache concerns into Zustand without a clear data layer

**Follow-ups**

- Document store vs hook choice in [frontend code patterns](../../engineering/guidelines/frontend-code-patterns.md)
