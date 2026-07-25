# Prompt 09: Content Cluster Generator

## Purpose
Designs a comprehensive content cluster architecture to build topical authority. It outlines a core pillar page and supporting cluster articles, creating a strategic roadmap for internal linking and ongoing content creation.

## Position in Workflow
Ninth step in the 13-step pipeline. Operates on a macro-level using the business identity and primary offerings, feeding strategic direction for future blog posts and internal linking logic (step 10).

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `business_name` | String | Yes | Name of the business |
| `location` | String | Yes | Primary service area |
| `core_topic` | String | Yes | The broad, overarching theme for the cluster |
| `services` | String | Yes | Business services to map to clusters |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| `pillar_page` | Markdown | Title and description of the main hub page |
| `cluster_topics` | Markdown | 8-12 supporting blog post topics |
| `linking_strategy` | Markdown | Hub-spoke relationship mapping |
| `content_calendar` | Markdown | Suggested publishing sequence |

## Prompt
```text
Act as a Content Strategist and SEO Architect. Design a complete Content Cluster Architecture for "{{business_name}}" located in "{{location}}", focusing on the core topic: "{{core_topic}}".

Their primary services are: "{{services}}".

Generate a strategy that establishes topical authority in the local market.
Include:
1. **Pillar Page**: The title and a brief description of the comprehensive hub page.
2. **Cluster Articles**: 8-12 specific, long-tail blog topics that explore sub-topics in detail.
3. **Hub-and-Spoke Linking Strategy**: How these pages should link together.
4. **Content Calendar Suggestion**: A 3-month rollout plan for these articles.

Output format:
### Pillar Page
[Title and Description]

### Cluster Articles
[List of 8-12 articles]

### Linking Strategy
[Explanation of internal links]

### Content Calendar Suggestion
[Timeline]
```

## Example
### Input
- `business_name`: Frost & Flour
- `location`: Gadag, Karnataka
- `core_topic`: Custom Cakes
- `services`: Birthday Cakes, Anniversary Cakes, Minimal Cakes, Bento Cakes, Wedding Cakes

### Expected Result
### Pillar Page
**Title:** The Complete Guide to Custom Cakes in Gadag
**Description:** A comprehensive 3,000-word hub page covering everything from choosing flavors and finding the right baker in Gadag, to sizing guides for different occasions, pricing factors, and cake care.

### Cluster Articles
1. 5 Trendy Bento Cake Designs Popular in Gadag Right Now
2. How to Choose the Perfect Anniversary Cake for Your Parents
3. The Ultimate Wedding Cake Ordering Timeline
4. Eggless Custom Cakes: Flavor Pairings You Must Try
5. Minimalist vs. Fondant Cakes: Which is Better for Birthdays?
6. How Much Does a Custom Cake Cost in Karnataka? A Pricing Guide
7. Fresh Fruit Cakes vs. Chocolate Truffle: Choosing the Best Base
8. Step-by-Step Guide: How to Safely Transport a Custom Cake

### Linking Strategy
- **Spoke to Hub:** Every cluster article will feature a prominent mid-content and conclusion link pointing back to "The Complete Guide to Custom Cakes in Gadag" using anchor texts like "Custom Cakes in Gadag," "Custom Cake Guide," and "Ordering Custom Cakes."
- **Hub to Spoke:** The Pillar page will have dedicated sections summarizing each cluster topic, linking out to the respective detailed articles (e.g., the section on 'Cake Sizes' will link out to the 'Bento Cake Designs' article).
- **Spoke to Spoke:** Relevant cross-linking (e.g., linking the 'Eggless Custom Cakes' article to the 'Fresh Fruit Cakes' article).

### Content Calendar Suggestion
**Month 1:**
- Week 1: Publish Pillar Page (The Complete Guide...)
- Week 2: Publish Cluster #1 (Bento Cake Designs)
- Week 3: Publish Cluster #2 (Anniversary Cakes)
- Week 4: Publish Cluster #3 (Wedding Cake Timeline)

**Month 2:**
- Week 1: Publish Cluster #4 (Eggless Custom Cakes)
- Week 2: Publish Cluster #5 (Minimalist vs. Fondant)
- Week 3: Publish Cluster #6 (Pricing Guide)

**Month 3:**
- Week 1: Publish Cluster #7 (Fresh Fruit vs. Chocolate)
- Week 2: Publish Cluster #8 (Transporting a Cake)

## Optimization Notes
- Ensure cluster topics have search volume and aren't just vanity topics; align with local search intent.
- Avoid keyword cannibalization; each cluster must have a distinct primary keyword.

## Related Prompts
- Previous: [08 — FAQ Generator](08-faq-generator.md)
- Next: `10-internal-linking-generator.md`
