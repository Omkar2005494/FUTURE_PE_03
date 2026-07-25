# Prompt Chaining Architecture

This flowchart outlines the data flow between all 13 prompts in the system. It groups the prompts into phases to visualize how outputs from one phase feed into the inputs of subsequent phases for a cohesive strategy.

```mermaid
flowchart LR
    subgraph Phase 1: Strategy
    P1["P01: Core Strategy"] --> P2["P02: Keywords"]
    end
    
    subgraph Phase 2: Content Planning
    P3["P03: Clusters"] --> P4["P04: Blog Titles"]
    end
    
    subgraph Phase 3: Content Creation
    P5["P05: Pillar Page"] --> P6["P06: Blog Post"]
    P6 --> P7["P07: Blog Metadata"]
    end
    
    P2 --> P3
    P4 --> P5
```
