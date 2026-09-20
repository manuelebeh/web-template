# ADR 0001: Atomic Design for UI structure

- **Status**: Accepted
- **Date**: 2026-01-13
- **Deciders**: web-template maintainers

## Context

The template needs a clear way to grow a React UI without every screen reinventing layout and control composition. Contributors (including from forks) need shared vocabulary for where a piece of UI belongs.

The project already points toward Atomic Design in contributing/dev guidance. The SPA currently ships early UI under `src/components/ui/` (e.g. shadcn primitives) and will grow toward atoms / molecules / organisms / templates as features land.

## Decision

Adopt **Atomic Design** as the structural direction for presentational UI in this repository:

1. Prefer small, reusable primitives first.
2. Compose upward into denser UI only when needed.
3. Keep route-level screens in `src/pages/`, not mixed into low-level UI folders.

Detailed classification rules, examples, and “when to break the pattern” belong in the Atomic Design guide (issue [#13](https://github.com/codesphere-dev/web-template/issues/13)), not in architecture overview docs.

## Consequences

**Positive**

- Shared language for reviews and onboarding
- Encourages reuse of primitives (Button, inputs, …)
- Separates page orchestration from presentational building blocks

**Negative / risks**

- Easy to over-categorize early; start simple and refine folders as the tree grows
- Requires discipline so business orchestration does not leak into atoms

**Follow-ups**

- Land `ATOMIC_DESIGN.md` via issue #13
- Mirror folder names under `src/components/` as the component set expands
