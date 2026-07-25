# Prompt 02: Keyword Intent Mapper

## Purpose
This prompt categorizes business services and target keywords into specific search intent categories (Informational, Navigational, Commercial, Transactional). This mapping is crucial for aligning the SEO content strategy with the user's actual journey, ensuring the right content is served at the right time.

## Position in Workflow
Step 02 in the 13-step pipeline. It takes the services and target audience from Step 01 and categorizes them, feeding the categorized structure into Step 03 (Keyword Research).

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Business Name | String | Yes | The name of the business |
| Location | String | Yes | Geographic location and target service area |
| Services/Products | List | Yes | Core offerings of the business |
| Target Audience | String | Yes | General description of the ideal customer |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| Intent Map | Markdown Table | A structured map of services to search intent categories with example queries |

## Prompt
```text
Act as an SEO Intent Strategist. Your goal is to map the core services of a business to the four primary search intent categories: Informational, Navigational, Commercial, and Transactional.

Business Name: {{Business Name}}
Location: {{Location}}
Services: {{Services/Products}}
Target Audience: {{Target Audience}}

For each service provided, generate realistic search queries a user in the specified target audience and location would type into Google. 
Categorize these queries into the four intent buckets. 

Provide your output as a well-structured Markdown table with the following columns:
- Service/Topic
- Informational Intent (Top of Funnel - researching, learning)
- Navigational Intent (Looking specifically for the brand or a local entity)
- Commercial Investigation (Middle of Funnel - comparing, looking for reviews/best options)
- Transactional Intent (Bottom of Funnel - ready to buy/order)

After the table, provide a brief strategic summary on which intent bucket should be prioritized for immediate revenue generation.
```

## Example
### Input
Business Name: Frost & Flour
Location: Gadag, Karnataka
Services: Birthday Cakes, Custom Cakes, Bento Cakes, Wedding Cakes
Target Audience: Local customers in Gadag, Karnataka

### Expected Result
**Keyword Intent Map for Frost & Flour**

| Service/Topic | Informational Intent (Awareness) | Navigational Intent (Brand/Local) | Commercial Investigation (Consideration) | Transactional Intent (Conversion) |
|---|---|---|---|---|
| **Birthday Cakes** | "cake design ideas for 1st birthday", "how to store a fresh cream cake" | "Frost and Flour birthday cakes", "cake shops near me Gadag" | "best homemade birthday cakes in Gadag", "eggless vs regular birthday cake Gadag" | "order birthday cake online Gadag", "buy fresh fruit birthday cake Gadag delivery" |
| **Custom Cakes** | "what is a fondant custom cake", "popular custom cake themes 2024" | "Frost and flour custom cakes", "Gadag custom bakery" | "custom cake bakers in Gadag reviews", "price of custom fondant cakes Gadag" | "order custom cake for anniversary Gadag", "book custom theme cake Gadag" |
| **Bento Cakes** | "what is a bento cake", "bento cake size in inches" | "Frost and Flour bento cakes", "Korean bento cake Gadag" | "best bento cakes in Gadag", "bento cake price in Karnataka" | "buy chocolate bento cake online Gadag", "mini bento cake delivery Gadag" |
| **Wedding Cakes** | "how much cake for 100 guests wedding", "wedding cake trends" | "Frost and Flour wedding cakes", "Gadag wedding cake decorators" | "top wedding cake bakers in Gadag", "tasting for wedding cakes Gadag" | "book 3 tier wedding cake Gadag", "custom wedding cake order Gadag" |

**Strategic Summary:**
For immediate revenue generation, **Frost & Flour should heavily prioritize Transactional and Commercial Investigation intents.** By targeting keywords like "order custom cake Gadag" and "best homemade birthday cakes in Gadag," the business will capture high-intent users who are ready to make a purchase for an upcoming event. Informational intent (e.g., "bento cake size") can be used for blog content to build local authority over time.

## Optimization Notes
- Ensure location modifiers are naturally integrated into the example queries.
- Ask the model to explicitly define the funnel stages (Awareness, Consideration, Conversion) to keep the mapping grounded in marketing reality.
- Review the generated queries to ensure they sound like real human searches, not robotic keyword strings.

## Related Prompts
- Previous: 01-business-analyzer.md
- Next: 03-keyword-research.md
