# Keyword Relationships Entity Relationship

This ER diagram illustrates the relationships between different types of keywords. It maps primary keywords to secondary and long-tail variants, as well as linking them to search intent and keyword clusters.

```mermaid
erDiagram
    PRIMARY_KEYWORD {
        string term
        int volume
        int difficulty
    }
    SECONDARY_KEYWORDS {
        string term
        int volume
        int difficulty
    }
    LONG_TAIL_KEYWORDS {
        string term
        int volume
        int difficulty
    }
    SEARCH_INTENT {
        string intent_type
    }
    FUNNEL_STAGE {
        string stage
    }
    KEYWORD_CLUSTER {
        string cluster_name
        string theme
    }
    CONTENT_PIECE {
        string title
        string url
    }

    PRIMARY_KEYWORD ||--|{ SECONDARY_KEYWORDS : "has"
    PRIMARY_KEYWORD ||--|{ LONG_TAIL_KEYWORDS : "has"
    PRIMARY_KEYWORD ||--|| SEARCH_INTENT : "has"
    PRIMARY_KEYWORD ||--|| FUNNEL_STAGE : "maps to"
    SECONDARY_KEYWORDS }|--|| KEYWORD_CLUSTER : "belong to"
    KEYWORD_CLUSTER ||--|| CONTENT_PIECE : "targets"
```
