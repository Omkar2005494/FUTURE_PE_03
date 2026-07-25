# Content Relationships Entity Relationship

This ER diagram outlines the architecture of content relationships. It connects pillar pages to cluster articles, internal links, FAQ entries, CTAs, and meta data.

```mermaid
erDiagram
    PILLAR_PAGE {
        string url
        string title
    }
    CLUSTER_ARTICLES {
        string url
        string title
        string topic
    }
    INTERNAL_LINKS {
        string source_url
        string target_url
        string anchor_text
    }
    FAQ_ENTRIES {
        string question
        string answer
    }
    CTAs {
        string cta_text
        string target_url
    }
    META_DATA {
        string title_tag
        string meta_description
    }
    CONTENT_CLUSTER {
        string cluster_name
        string theme
    }

    PILLAR_PAGE ||--|{ CLUSTER_ARTICLES : "has"
    CLUSTER_ARTICLES ||--|{ INTERNAL_LINKS : "have"
    CLUSTER_ARTICLES ||--|{ FAQ_ENTRIES : "have"
    CLUSTER_ARTICLES ||--|{ CTAs : "have"
    CLUSTER_ARTICLES ||--|| META_DATA : "have"
    PILLAR_PAGE ||--|| CONTENT_CLUSTER : "has"
    CONTENT_CLUSTER ||--|{ CLUSTER_ARTICLES : "contains"
```
