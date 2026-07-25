# Blog Pack Structure Entity Relationship

This ER diagram details the internal structure of a complete blog pack. It shows the composition of the pack, including the main blog post, meta data, FAQs, CTAs, local SEO data, and schema markup.

```mermaid
erDiagram
    BLOG_PACK {
        string pack_id
        string status
    }
    BLOG_POST {
        string title
        int word_count
        float readability_score
        float keyword_density
    }
    META_DATA {
        string title_tag
        string description
    }
    FAQ_SECTION {
        int faq_count
    }
    INTERNAL_LINKS {
        string target
        string anchor
    }
    CTAs {
        string text
        string action
    }
    LOCAL_SEO_DATA {
        string region
        string local_keyword
    }
    SCHEMA_MARKUP {
        string type
    }
    HEADINGS {
        string level
        string text
    }
    PARAGRAPHS {
        string content
    }
    FAQ_ENTRIES {
        string question
        string answer
    }
    FAQ_SCHEMA {
        string json_ld
    }
    LOCAL_BUSINESS_SCHEMA {
        string json_ld
    }

    BLOG_PACK ||--|| BLOG_POST : "contains"
    BLOG_PACK ||--|| META_DATA : "contains"
    BLOG_PACK ||--|| FAQ_SECTION : "contains"
    BLOG_PACK ||--|{ INTERNAL_LINKS : "contains"
    BLOG_PACK ||--|{ CTAs : "contains"
    BLOG_PACK ||--|| LOCAL_SEO_DATA : "contains"
    BLOG_PACK ||--|| SCHEMA_MARKUP : "contains"
    BLOG_POST ||--|{ HEADINGS : "has"
    BLOG_POST ||--|{ PARAGRAPHS : "has"
    FAQ_SECTION ||--|{ FAQ_ENTRIES : "has"
    SCHEMA_MARKUP ||--|| FAQ_SCHEMA : "has"
    SCHEMA_MARKUP ||--|| LOCAL_BUSINESS_SCHEMA : "has"
```
