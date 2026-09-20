# Frontend code patterns

Practical patterns for this SPA. For structural diagrams, see [architecture/component.md](../../architecture/component.md). For TypeScript depth, see [typescript-patterns.md](../typescript-patterns.md).

## Custom hook (local state)

```typescript
// src/hooks/use-counter.ts
import { useState } from "react";

export default function useCounter(initialValue: number = 0) {
  const [count, setCount] = useState<number>(initialValue);

  const increment = () => setCount((prev) => prev + 1);
  const decrement = () => setCount((prev) => prev - 1);
  const reset = () => setCount(initialValue);

  return { count, increment, decrement, reset };
}
```

Use a hook when the state is **local to a feature surface**. Prefer a Zustand store when multiple distant trees need the same state.

## Zustand store (shared state)

```typescript
// src/store/counter.ts
import { create } from "zustand";
import { immer } from "zustand/middleware/immer";

type State = { count: number };
type Actions = { increment: () => void; reset: () => void };

export const useCounterStore = create<State & Actions>()(
  immer((set) => ({
    count: 0,
    increment: () => {
      set((state) => {
        state.count += 1;
      });
    },
    reset: () => {
      set((state) => {
        state.count = 0;
      });
    },
  }))
);
```

## UI component (shadcn-style primitive)

Keep primitives presentational: variants via `cva`, composition via Radix `Slot` when `asChild` is needed. See `src/components/ui/button.tsx`.

```typescript
import { Button } from "@/components/ui/button";

export function Example() {
  return <Button variant="secondary">Save</Button>;
}
```

## Adding a screen

1. Add a page under `src/pages/`.
2. Register a route in `src/routes/`.
3. Compose existing UI from `src/components/`; extract a new primitive only when reuse is clear.
4. Put shared state in `src/store/`; keep ephemeral UI state in the page or a hook.

## Related

- [ADR 0001 — Atomic Design](../../governance/adr/0001-atomic-design.md)
- [ADR 0003 — Zustand](../../governance/adr/0003-zustand-state.md)
- [Technology stack](./technology-stack.md)
