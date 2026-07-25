# Blog Generation States

This state diagram models the lifecycle of a blog post during generation. It tracks the post through stages like ideation, drafting, and optimization, including the review process.

```mermaid
stateDiagram-v2
    [*] --> Ideation: Initial idea
    Ideation --> Research: Gathering facts
    Research --> Outlining: Structuring content
    Outlining --> Drafting: Writing the post
    Drafting --> Optimizing: SEO improvements
    Optimizing --> Reviewing: Final check
    
    state ReviewDecision <<choice>>
    Reviewing --> ReviewDecision
    ReviewDecision --> Approved: Content meets standards
    ReviewDecision --> NeedsRevision: Content needs work
    NeedsRevision --> Drafting
    Approved --> Published: Live on site
    Published --> [*]
```
