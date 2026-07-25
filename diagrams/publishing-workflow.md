# Publishing Workflow

This flowchart details the final steps taken to move a completed blog pack into a live CMS. It covers essential pre-publish checks like image optimization and mobile previews.

```mermaid
flowchart LR
    FBP["Final Blog Pack"] --> CMS["CMS Upload"]
    CMS --> MTI["Meta Tag Insertion"]
    MTI --> SM["Schema Markup"]
    SM --> IO["Image Optimization"]
    IO --> ILV["Internal Link Verification"]
    ILV --> MP["Mobile Preview"]
    MP --> FQA["Final QA"]
    FQA --> PUB["Publish"]
    PUB --> PERF["Performance Monitoring"]
```
