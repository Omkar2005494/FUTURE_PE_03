# SEO Blog Generation Sequence

This sequence diagram illustrates the full blog generation pipeline. It covers everything from generating the initial outline to drafting content, FAQs, and CTAs, resulting in a fully assembled blog pack.

```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    participant AI as AI Model
    
    U->>S: Triggers generation
    S->>S: Runs Outline Generator
    S->>AI: Requests outline
    AI-->>S: Produces H1-H3 structure
    S->>S: Runs Blog Writer
    S->>AI: Requests blog content
    AI-->>S: Drafts 2000+ words
    S->>S: Runs FAQ Generator
    S->>AI: Requests FAQs and Schema
    AI-->>S: Creates FAQ + schema
    S->>S: Runs CTA Generator
    S->>AI: Requests CTAs
    AI-->>S: Produces CTAs
    S->>S: Assembles final pack
```
