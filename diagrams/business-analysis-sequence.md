# Business Analysis Sequence

This sequence diagram demonstrates the business analysis workflow using the toolkit. It outlines the process of extracting details like audience, services, and USPs, and mapping keyword intents, using "Frost & Flour" as an example.

```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    participant AI as AI Model
    
    U->>S: Provides business details (e.g., Frost & Flour)
    S->>S: Runs Business Analyzer prompt
    S->>AI: Sends business details
    AI-->>S: Extracts audience, services, USPs
    S->>S: Validates output
    S->>S: Stores business profile
    S->>S: Feeds profile into Keyword Intent Mapper
    S->>AI: Sends profile for mapping
    AI-->>S: Maps keyword intents
    S->>S: Stores intent map
```
