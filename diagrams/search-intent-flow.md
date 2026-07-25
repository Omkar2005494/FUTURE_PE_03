# Search Intent Flow
How a user query maps to intent and content type.

```mermaid
flowchart LR
    Query["User Query"] --> Classify{"Classify Intent"}
    Classify -->|Info| Informational["Informational Content (Guides)"]
    Classify -->|Nav| Navigational["Navigational (Brand Pages)"]
    Classify -->|Com| Commercial["Commercial (Comparisons)"]
    Classify -->|Trans| Transactional["Transactional (Product Pages)"]
```
