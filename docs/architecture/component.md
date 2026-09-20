# Components (C4 Level 3)

Internal structure of the **React Client** container. Backend component views live in the backend repository.

Atomic Design (atoms → molecules → organisms → templates) is the intended UI direction for this template. Practical classification rules and examples belong in issue [#13](https://github.com/codesphere-dev/web-template/issues/13), not in this document.

```mermaid
C4Component
    title Frontend Component Diagram

    Container_Boundary(client, "React Client") {
        Component(routes, "Routes", "React Router", "Maps URLs to pages")
        Component(pages, "Pages", "React", "Route-level screens and layouts")
        Component(ui, "UI Components", "React, shadcn/ui", "Reusable presentational pieces (Atomic Design direction)")
        Component(hooks, "Custom Hooks", "React Hooks", "Reusable stateful UI logic")
        Component(store, "State Store", "Zustand", "Shared client state")
        Component(lib, "Lib / Utils", "TypeScript", "Helpers (e.g. cn)")
    }

    System_Ext(api, "Backend API", "Optional")

    Rel(routes, pages, "Renders")
    Rel(pages, ui, "Composes")
    Rel(pages, hooks, "Uses")
    Rel(pages, store, "Reads/writes")
    Rel(hooks, store, "May use")
    Rel(ui, lib, "Uses")
    Rel(pages, api, "HTTPS", "When a backend is configured")
```

## Layers (as in `src/`)

| Layer | Path | Role |
| --- | --- | --- |
| Routes | `src/routes/` | Router configuration |
| Pages | `src/pages/` | Screens bound to routes |
| UI | `src/components/` | Presentational and shared UI (`ui/`, errors, …) |
| Hooks | `src/hooks/` | Reusable React hooks |
| Store | `src/store/` | Zustand stores |
| Lib | `src/lib/` | Pure helpers |

Dependency direction: **pages/routes → hooks/store/ui → lib**. UI components should not own domain API orchestration; hooks and pages coordinate that.

---

## Code view (Level 4)

Zoom into a few real modules — not a style guide. Implementation patterns live in [frontend code patterns](../engineering/guidelines/frontend-code-patterns.md).

### `useCounterStore` (Zustand)

```mermaid
classDiagram
    class useCounterStore {
        +number count
        +increment() void
        +reset() void
    }
    note for useCounterStore "src/store/counter.ts\ncreate() + immer middleware"
```

### `Button` (UI atom)

```mermaid
classDiagram
    class Button {
        +variant VariantProps
        +size VariantProps
        +asChild boolean
        +className string
    }
    class buttonVariants {
        <<cva>>
        +default
        +destructive
        +outline
        +secondary
        +ghost
        +link
    }
    Button ..> buttonVariants : styles via
    note for Button "src/components/ui/button.tsx"
```

### Module dependencies

```mermaid
flowchart LR
    routes[routes] --> pages[pages]
    pages --> ui[components]
    pages --> hooks[hooks]
    pages --> store[store]
    hooks --> store
    ui --> lib[lib]
```

## Related

- [Architecture index](./index.md)
- [Containers](./c4/containers.md)
- [Frontend code patterns](../engineering/guidelines/frontend-code-patterns.md)
- [Technology stack](../engineering/guidelines/technology-stack.md)
