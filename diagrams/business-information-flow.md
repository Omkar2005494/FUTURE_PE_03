# Business Information Flow

This diagram shows how business information flows from the initial input through all 13 prompts in the AI SEO Content Generator. Business data feeds into multiple prompts simultaneously (like Prompt 01, 03, 11) and propagates downstream.

```mermaid
flowchart LR
    BI["Business Info (Frost & Flour)"] --> P01["Prompt 01: Core Strategy"]
    BI --> P03["Prompt 03: Content Clusters"]
    BI --> P11["Prompt 11: Local SEO"]
    
    P01 --> P02["Prompt 02: Keyword Research"]
    P01 --> P05["Prompt 05: Pillar Content"]
    P03 --> P04["Prompt 04: Blog Strategy"]
    P04 --> P06["Prompt 06: Blog Drafting"]
```
