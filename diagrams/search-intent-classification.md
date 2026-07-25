# Search Intent Classification

This flowchart illustrates how search queries are analyzed and classified into one of four intent categories. It provides examples specific to the Frost & Flour bakery context.

```mermaid
flowchart TD
    UQI["User Query Input"] --> KA["Keyword Analysis"]
    KA --> IS["Intent Signals (Modifiers, Action Verbs)"]
    
    IS --> INF["Informational"]
    IS --> NAV["Navigational"]
    IS --> COM["Commercial"]
    IS --> TXN["Transactional"]
    
    INF --> EX1["Example: 'How to cut a tall cake'"]
    NAV --> EX2["Example: 'Frost & Flour location'"]
    COM --> EX3["Example: 'Best custom cakes in Gadag'"]
    TXN --> EX4["Example: 'Order birthday cake online Gadag'"]
```
