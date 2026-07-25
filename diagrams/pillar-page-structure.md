# Pillar Page Structure

This graph shows the structural hierarchy of a pillar page. It demonstrates how main sections (H2) and subsections (H3) are organized, along with internal links pointing to cluster articles for SEO authority.

```mermaid
graph TD
    PP["H1: Custom Cakes in Gadag (Pillar Page)"] --> H2_1["H2: Why Choose Custom Cakes?"]
    PP --> H2_2["H2: Types of Cakes We Offer"]
    PP --> H2_3["H2: How to Order"]
    PP --> H2_4["H2: Pricing"]
    PP --> H2_5["H2: FAQ"]
    
    H2_2 --> H3_1["H3: Birthday Cakes"]
    H2_2 --> H3_2["H3: Wedding Cakes"]
    
    PP -.->|Internal Link| CA1["Cluster Article: Best Birthday Cakes"]
    PP -.->|Internal Link| CA2["Cluster Article: Wedding Cake Trends"]
```
