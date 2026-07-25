# Prompt Execution Sequence

This sequence diagram illustrates the interaction between the User, AI Model, and Prompt Templates for a single prompt execution cycle. It shows the flow from preparing inputs to approving the final structured output.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Prompt Templates
    participant AI as AI Model
    
    U->>P: Prepares inputs
    P->>U: Formats prompt
    U->>AI: Sends prompt to AI
    AI-->>AI: Processes request
    AI-->>U: Returns structured output
    U->>U: Reviews output
    alt Output is acceptable
        U->>U: Approves output
    else Needs refinement
        U->>U: Revises prompt
        U->>AI: Sends revised prompt
        AI-->>U: Returns updated output
    end
    U->>P: Output saved for next prompt
```
