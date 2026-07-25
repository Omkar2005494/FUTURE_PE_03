# Model Interaction Sequence

This sequence diagram explains how the toolkit interacts with various AI models. It highlights the model-agnostic design, showing how prompts are formatted and responses are validated regardless of the specific underlying model.

```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    participant M as AI Model (GPT-5.5/Claude/Gemini)
    
    Note over S,M: Model-agnostic design allows seamless integration
    U->>S: Selects model (e.g., GPT-5.5)
    S->>S: Formats prompt with model-specific optimizations
    S->>M: Sends to API
    M-->>M: Processes
    M-->>S: Returns response
    S->>S: Parses structured output
    S->>S: Validates against expected schema
    S->>S: Output stored
```
