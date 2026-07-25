# Evaluation Pipeline Diagram

This flowchart displays how content is programmatically evaluated and scored across multiple dimensions. The resulting aggregate score dictates the next action for the content piece.

```mermaid
flowchart LR
    Input["Content Input"] --> ScoreMods["Scoring Modules"]
    
    ScoreMods --> S1["SEO: 0-100"]
    ScoreMods --> S2["Readability: 0-100"]
    ScoreMods --> S3["Accuracy: 0-100"]
    ScoreMods --> S4["Engagement: 0-100"]
    
    S1 & S2 & S3 & S4 --> WAS["Weighted Aggregate Score"]
    WAS --> Grade["Grade (A/B/C/D/F)"]
    
    Grade -->|A/B| Act1["Publish"]
    Grade -->|C/D| Act2["Revise"]
    Grade -->|F| Act3["Reject"]
```
