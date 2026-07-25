# Content Cluster Architecture
Frost & Flour content cluster with pillar page and cluster articles.

```mermaid
graph TD
    Pillar(("Pillar: Custom Cakes Guide"))
    Pillar --- Sp1["Birthday Cakes"]
    Pillar --- Sp2["Anniversary Cakes"]
    Pillar --- Sp3["Wedding Cakes"]
    Pillar --- Sp4["Minimalist Cakes"]
    Pillar --- Sp5["Bento Cakes"]
    Pillar --- Sp6["Custom Theme Cakes"]
    Pillar --- Sp7["Homemade vs Bakery"]
    
    Sp1 -.-> Sp6
    Sp2 -.-> Sp3
    Sp4 -.-> Sp5
```
