# Business Data Model Entity Relationship

This ER diagram defines the data model for business entities. It shows the relationships between a business and its services, locations, target audiences, and unique selling propositions.

```mermaid
erDiagram
    BUSINESS {
        string name
        string industry
        string brand_voice
    }
    SERVICES {
        string service_name
        string description
        float price
    }
    LOCATION {
        string address
        string city
        string state
    }
    TARGET_AUDIENCES {
        string demographic
        string psychographic
    }
    USPs {
        string differentiator
        string benefit
    }
    KEYWORDS {
        string term
        int search_volume
    }
    SEARCH_INTENT {
        string intent_type
    }
    PAIN_POINTS {
        string issue
        string solution
    }

    BUSINESS ||--|{ SERVICES : "has"
    BUSINESS ||--|| LOCATION : "has"
    BUSINESS ||--|{ TARGET_AUDIENCES : "has"
    BUSINESS ||--|{ USPs : "has"
    SERVICES ||--|{ KEYWORDS : "have"
    KEYWORDS ||--|| SEARCH_INTENT : "have"
    TARGET_AUDIENCES ||--|{ PAIN_POINTS : "have"
```
