# Prompt Workflow
The sequence of the 13 prompts used in the generation pipeline.

```mermaid
flowchart LR
    subgraph Phase1["Research Phase"]
        P1["Prompt 01: Strategy"] --> P2["Prompt 02: Keywords"]
        P2 --> P3["Prompt 03: Intent"]
    end
    subgraph Phase2["Generation Phase"]
        P3 --> P4["Prompt 04: Outline"]
        P4 --> P5["Prompt 05: Draft"]
    end
    subgraph Phase3["Optimization Phase"]
        P5 --> P6["Prompt 06: SEO"]
    end
    subgraph Phase4["Assembly Phase"]
        P6 --> P13["Prompt 13: Final Pack"]
    end
```
