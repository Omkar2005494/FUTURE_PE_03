# SEO Pipeline States

This state diagram depicts the stages of the SEO pipeline. It shows the flow from business analysis to content planning, generation, and quality assurance before publication.

```mermaid
stateDiagram-v2
    [*] --> BusinessAnalysis
    BusinessAnalysis --> KeywordResearch
    KeywordResearch --> ContentPlanning
    ContentPlanning --> ContentGeneration
    ContentGeneration --> SEOOptimization
    SEOOptimization --> QualityCheck
    
    state QADecision <<choice>>
    QualityCheck --> QADecision
    QADecision --> ReadyToPublish: Passed QA
    QADecision --> RevisionNeeded: Failed QA
    RevisionNeeded --> ContentGeneration
    ReadyToPublish --> Published
    Published --> Monitoring
    Monitoring --> [*]
```
