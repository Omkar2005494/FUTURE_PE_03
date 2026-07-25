# Repository Workflow States

This state diagram outlines the user's journey through the repository. It captures how a user transitions from exploring the repository to reading documentation, viewing examples, and eventually running and chaining prompts.

```mermaid
stateDiagram-v2
    [*] --> Exploring
    
    state ExploreChoice <<choice>>
    Exploring --> ExploreChoice
    
    ExploreChoice --> ReadingDocs
    ExploreChoice --> RunningPrompts
    ExploreChoice --> ViewingExamples
    
    ReadingDocs --> RunningPrompts
    ViewingExamples --> RunningPrompts
    
    RunningPrompts --> ChainingPrompts
    ChainingPrompts --> AssemblingPack
    AssemblingPack --> Publishing
    Publishing --> [*]
```
