# Content Review Flowchart

This diagram focuses specifically on the review and approval loop for drafted content. It highlights the decision diamond where content is either approved or sent back for revisions.

```mermaid
flowchart TD
    Draft["AI-generated Draft"] --> Auto["Automated Checks (Grammar, SEO)"]
    Auto --> Human["Human Review (Tone, Brand)"]
    
    Human --> Decision{"Pass / Fail?"}
    
    Decision -->|Fail| Notes["Revision Notes"]
    Notes --> Regen["Re-generate"]
    Regen --> Draft
    
    Decision -->|Pass| Approve["Approve for Publishing"]
```
