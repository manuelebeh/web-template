# Technology stack

Stack actually used by this template (frontend SPA). Backend and cloud choices are out of scope for this repository.

## Runtime & language

| Area | Choice |
| --- | --- |
| Language | TypeScript |
| UI library | React 19 |
| Bundler / dev server | Vite 7 |
| Package manager | Bun (lockfile present); npm-compatible scripts |

## Application libraries

| Area | Choice |
| --- | --- |
| Routing | React Router 7 |
| Client state | Zustand (+ Immer middleware) |
| Styling | Tailwind CSS 4 |
| UI primitives | shadcn/ui patterns, Radix Slot, class-variance-authority |
| Icons | lucide-react |

## Tooling

| Area | Choice |
| --- | --- |
| Lint | ESLint (typescript-eslint, React Hooks) |
| Types | `tsc -b` in the build script |

## Related

- [Architecture index](../../architecture/index.md)
- [ADR 0002 — TypeScript](../../governance/adr/0002-typescript.md)
- [ADR 0003 — Zustand](../../governance/adr/0003-zustand-state.md)
