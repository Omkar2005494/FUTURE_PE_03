# CTA Decision Flow

This decision tree helps determine the optimal placement, type, and format for a Call to Action (CTA) within a blog post. It considers user intent and content position to maximize conversion rates.

```mermaid
flowchart TD
    BST["Blog Section Type"] --> CP["Content Position"]
    CP -->|Intro/Mid| UI1["Informational Intent"]
    CP -->|Conclusion| UI2["Transactional Intent"]
    
    UI1 --> CTA1["Soft CTA (e.g., 'Read More')"]
    UI2 --> CTA2["Hard CTA (e.g., 'Order Cake Now')"]
    
    CTA1 --> F1["Text Link"]
    CTA2 --> F2["WhatsApp Button / Banner"]
```
