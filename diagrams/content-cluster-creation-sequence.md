# Content Cluster Creation Sequence

This sequence diagram shows the process of creating a content cluster. It details how a pillar topic is expanded into multiple cluster topics and how internal linking architecture is mapped.

```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    participant AI as AI Model
    
    U->>S: Defines pillar topic
    S->>S: Runs Content Cluster Generator
    S->>AI: Requests cluster topics
    AI-->>S: Identifies 10 cluster topics
    S->>S: Runs Internal Linking Generator
    S->>AI: Requests linking architecture
    AI-->>S: Maps link architecture
    S->>S: Creates content calendar
    S->>U: Presents cluster plan
    U->>U: Reviews and approves cluster plan
```
