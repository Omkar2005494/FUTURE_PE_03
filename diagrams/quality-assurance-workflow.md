# Quality Assurance Workflow

This diagram outlines the QA process for AI-generated content before it gets published. It includes automated checks and human review steps to ensure accuracy, brand voice alignment, and SEO quality.

```mermaid
flowchart TD
    AI["AI-generated Output"] --> SEO["SEO Check"]
    SEO --> RC["Readability Check"]
    RC --> FA["Factual Accuracy Check"]
    FA --> BV["Brand Voice Alignment"]
    BV --> SV["Schema Validation"]
    SV --> HR["Human Review"]
    
    HR -->|Pass| AP["Approved for Publishing"]
    HR -->|Fail| RL["Revision Loop"]
    RL --> AI
```
