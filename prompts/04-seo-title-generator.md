# Prompt 04: SEO Title Generator

## Purpose
This prompt generates highly clickable, SEO-optimized blog post and page titles. It balances search engine requirements (keyword placement) with human psychology (curiosity, power words) to maximize Click-Through Rate (CTR).

## Position in Workflow
Step 04 in the 13-step pipeline. Takes the targeted keywords generated in Step 03 and turns them into actual content angles and titles, preparing for meta description generation (Step 05) and outlining (Step 06).

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Primary Keyword | String | Yes | The main keyword to target |
| Business Context | String | Yes | Business name and unique selling points |
| Target Audience | String | Yes | Who the title should appeal to |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| Title Options | Markdown List | 5-10 SEO-optimized titles categorized by angle (Listicle, How-to, Question, Local) |

## Prompt
```text
Act as an expert SEO Copywriter. I need 10 highly clickable, SEO-optimized blog post titles for a specific keyword.

Primary Keyword: {{Primary Keyword}}
Business Context: {{Business Context}}
Target Audience: {{Target Audience}}

Rules for Titles:
1. Must include the exact Primary Keyword (preferably near the beginning).
2. Must be between 50-60 characters to avoid truncation in Google SERPs.
3. Must use psychological triggers or power words (e.g., Best, Ultimate, Secret, Guide, Top).
4. Must appeal directly to the Target Audience.
5. Create variations based on different angles: Listicles, How-to/Guides, Question-based, and Local/Brand-focused.

Provide the titles in a categorized markdown list, including the character count for each.
```

## Example
### Input
Primary Keyword: custom birthday cakes Gadag
Business Context: Frost & Flour (homemade, fresh ingredients, local delivery)
Target Audience: Parents and locals looking for premium celebration cakes

### Expected Result
**SEO-Optimized Titles for: "custom birthday cakes Gadag"**

**Listicle Angle**
1. Top 5 Custom Birthday Cakes Gadag Kids Will Love (52 chars)
2. 7 Best Custom Birthday Cakes Gadag Has to Offer (50 chars)

**How-To / Guide Angle**
3. How to Order Custom Birthday Cakes Gadag Style (47 chars)
4. The Ultimate Guide to Custom Birthday Cakes Gadag (51 chars)

**Question / Curiosity Angle**
5. Looking for Custom Birthday Cakes Gadag? Read This! (53 chars)
6. Why Choose Our Custom Birthday Cakes Gadag? (45 chars)

**Local / Brand Focused (Frost & Flour)**
7. Frost & Flour: Best Custom Birthday Cakes Gadag (49 chars)
8. Fresh Homemade Custom Birthday Cakes Gadag Delivery (53 chars)
9. Order Stunning Custom Birthday Cakes Gadag Today (50 chars)
10. Premium Custom Birthday Cakes Gadag | Frost & Flour (54 chars)

## Optimization Notes
- Strict character count constraints (50-60 chars) are crucial. Some AI models struggle with exact character counting; reminding them of the limit explicitly helps.
- Asking for different "angles" ensures variety, giving the content team options depending on the intent (e.g., choosing a Listicle for commercial intent, or a How-to for informational).
- Ensure the model doesn't sacrifice readability just to stuff the keyword at the front.

## Related Prompts
- Previous: 03-keyword-research.md
- Next: 05-meta-generator.md
