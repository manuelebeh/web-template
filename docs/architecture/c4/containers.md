# Containers (C4 Level 2)

How responsibilities are split for **this** template: a single React SPA. External APIs or databases are shown as outside systems when a fork adds them — they are not part of this repository today.

```mermaid
C4Container
    title Container Diagram - web-template

    Person(user, "End User", "Uses the application in a browser")

    System_Ext(browser, "Web Browser", "Chrome, Firefox, Safari, Edge")

    Container_Boundary(webapp, "Web Template") {
        Container(client, "React Client", "React, TypeScript, Vite", "Single Page Application: UI, routing, and client state")
    }

    System_Ext(api, "Backend API", "Optional — owned by the backend repository")

    Rel(user, browser, "Uses")
    Rel(browser, client, "HTTPS", "Loads and runs the SPA")
    Rel(client, api, "HTTPS/REST", "API calls when a backend is configured")
```

## Containers in this repository

### React Client

- **Technology**: React 19, TypeScript, Vite
- **Responsibility**: UI, client-side routing, local/client state, talking to any configured API
- **Source**: [`src/`](../../../src/)

## External systems (not in this repo)

| System | Role |
| --- | --- |
| Web Browser | Runs the SPA |
| Backend API | Optional; documented in the backend repository when present |

System context and organizational boundaries belong in the **orchestrator** repository, not here.

## Related

- [Architecture index](../index.md)
- [Frontend components](../component.md)
