# Architecture

This repository documents the **web-template** frontend using the [C4 model](https://c4model.com/) at the levels that belong here: containers, components, and code. It is a Vite + React + TypeScript single-page application template.

## Scope of this repository

| C4 level | Where it lives |
| --- | --- |
| Context / system boundaries | Orchestrator repository (`context.md`, `system-boundaries`) — not maintained here |
| Containers | [c4/containers.md](./c4/containers.md) |
| Components (frontend) | [component.md](./component.md) |
| Components (backend) | Backend repository — not maintained here |
| Code | [component.md § Code view](./component.md#code-view-level-4) |

## C4 overview

- **Context**: system and its users/external systems (orchestrator)
- **Container**: runnable/deployable units — this SPA and what it talks to
- **Component**: major building blocks inside the React client
- **Code**: zoom into a few real types/modules

## Architectural decisions

One decision per file under [`docs/governance/adr/`](../governance/adr/):

- [0001 — Atomic Design direction](../governance/adr/0001-atomic-design.md)
- [0002 — TypeScript](../governance/adr/0002-typescript.md)
- [0003 — Zustand for client state](../governance/adr/0003-zustand-state.md)

## Deployment

Keep deployment diagrams small and factual. See [Deployment](#deployment) below — development and a simple static live layout only. No cloud-provider speculation.

### Deployment — Development

```mermaid
flowchart LR
  developer[Developer] --> vite[Vite_dev_server]
  vite --> spa[React_SPA_src]
```

### Deployment — Live (static)

```mermaid
flowchart LR
  user[End_user] -->|HTTPS| host[Static_host]
  host --> assets[vite_build_assets]
```

Run locally with the project package scripts (`dev`, `build`, `preview`). Exact hosting choice is left to each fork.

## Related documentation

- [Containers](./c4/containers.md)
- [Components & code](./component.md)
- [Technology stack](../engineering/guidelines/technology-stack.md)
- [Frontend code patterns](../engineering/guidelines/frontend-code-patterns.md)
- [TypeScript patterns](../engineering/typescript-patterns.md)
- [Good practices](../engineering/good-practices.md)
- [Development guide](../../DEV.md)
- [Contributing](../../CONTRIBUTING.md)

## References

- [C4 Model](https://c4model.com/)
- [C4 Code example](https://c4model.com/example/#Code)
- [C4 Deployment examples](https://c4model.com/example/#Deployment-Development)
