# Keyword Intent Mapping Flow

This flowchart demonstrates the process of classifying raw keywords by search intent and mapping them to appropriate content formats. This is essential for targeting the right stage of the customer journey.

```mermaid
flowchart TD
    RK["Raw Keywords (e.g., 'custom cake Gadag')"] --> IC["Intent Classification"]
    
    IC --> I["Informational"]
    IC --> N["Navigational"]
    IC --> C["Commercial"]
    IC --> T["Transactional"]
    
    I --> AW["Awareness Stage"]
    N --> CO["Consideration Stage"]
    C --> CO
    T --> DE["Decision Stage"]
    
    AW --> CF1["Blog Post / FAQ"]
    CO --> CF2["Product Page / Landing Page"]
    DE --> CF3["Booking Page"]
```
