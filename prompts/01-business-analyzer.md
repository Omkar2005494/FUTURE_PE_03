# Prompt 01: Business Analyzer

## Purpose
This prompt analyzes a business to extract foundational details such as its core offerings, target audience, unique selling propositions (USPs), and brand voice. This analysis forms the bedrock of the entire SEO and content generation workflow, ensuring all subsequent content is perfectly aligned with the business's real-world identity.

## Position in Workflow
Step 01 in the 13-step pipeline. It requires basic raw business information as input and feeds its structured output into all subsequent steps (such as Keyword Intent Mapping and Keyword Research) to maintain brand consistency.

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Business Name | String | Yes | The name of the business |
| Location | String | Yes | Geographic location and target service area |
| Services/Products | List | Yes | Core offerings of the business |
| Target Audience | String | Yes | General description of the ideal customer |
| USPs | List | Yes | What makes the business unique |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| Business Profile | JSON/Markdown | Structured breakdown of business type, audience, geographic focus, services, USPs, competitive landscape, brand voice, and pain points |

## Prompt
```text
Act as an expert Business Analyst and SEO Strategist. Your task is to deeply analyze the provided business details and generate a comprehensive Business Profile that will guide an entire SEO content strategy.

Analyze the following business information:
Business Name: {{Business Name}}
Location: {{Location}}
Services/Products: {{Services/Products}}
Target Audience: {{Target Audience}}
USPs: {{USPs}}

Based on this input, extract and expand upon the following dimensions in a structured format:
1. Business Type & Industry Category
2. Detailed Target Audience Personas (Demographics, Psychographics)
3. Geographic Focus & Local SEO Potential
4. Core Services/Products Breakdown (with features & benefits)
5. Unique Selling Propositions (USPs) & Competitive Advantage
6. Likely Competitive Landscape
7. Recommended Brand Voice & Tone
8. Core Customer Pain Points Addressed

Provide your analysis in a highly detailed, professional Markdown structure. Think step-by-step and ensure the output is directly actionable for a content team.
```

## Example
### Input
Business Name: Frost & Flour
Location: Gadag, Karnataka
Services/Products: Birthday Cakes, Anniversary Cakes, Custom Cakes, Minimal Cakes, Bento Cakes, Wedding Cakes, Fresh Homemade Cakes
Target Audience: Local customers in Gadag, Karnataka; people searching for custom cakes online
USPs: Homemade, fresh ingredients, custom designs, local delivery in Gadag

### Expected Result
**Business Profile: Frost & Flour**

**1. Business Type & Industry Category**
- **Type:** Custom Homemade Bakery & Cake Shop
- **Industry:** Food & Beverage, Local Artisan Bakery, E-commerce (Local Delivery)

**2. Detailed Target Audience Personas**
- **Persona A: The Caring Parent:** Mothers and fathers in Gadag looking for safe, high-quality, and visually appealing custom birthday cakes for their children. They value fresh ingredients over mass-produced alternatives.
- **Persona B: The Romantic Partner:** Individuals planning anniversaries or Valentine's Day surprises. They often seek minimal, bento, or elegant custom cakes to make their partner feel special.
- **Persona C: The Event Planner/Bride:** Looking for reliable, stunning, and delicious wedding or engagement cakes within the Gadag region.

**3. Geographic Focus & Local SEO Potential**
- **Primary Market:** Gadag city and surrounding local areas in Karnataka.
- **Local SEO Potential:** High. Keywords like "custom cakes in Gadag", "cake delivery near me Gadag", and "homemade bakery Gadag" have strong intent and low competition.

**4. Core Services/Products Breakdown**
- **Birthday Cakes:** Custom themes, fresh ingredients. Benefit: Memorable celebrations.
- **Anniversary Cakes:** Elegant designs, romantic themes. Benefit: Perfect milestone markers.
- **Custom Cakes:** Tailor-made designs based on customer requests. Benefit: Personalization.
- **Minimal & Bento Cakes:** Trendy, small-sized cakes for intimate celebrations. Benefit: Cost-effective, aesthetic, perfect for small groups or social media sharing.
- **Wedding Cakes:** Tiered, premium cakes. Benefit: Centerpiece for the big day.
- **Fresh Homemade Cakes:** Baked to order without preservatives. Benefit: Healthier, superior taste.

**5. Unique Selling Propositions (USPs) & Competitive Advantage**
- **100% Homemade:** Differentiates from commercial bakeries by offering a personal, artisanal touch.
- **Fresh Ingredients:** Commitment to quality and health, appealing to conscious consumers.
- **Custom Designs:** Ability to bring any customer vision to life.
- **Local Delivery:** Convenience factor for residents of Gadag.

**6. Likely Competitive Landscape**
- **Direct Competitors:** Local traditional bakeries in Gadag (often lacking online presence or custom design capabilities).
- **Indirect Competitors:** Supermarket bakery sections (competing on price, but losing on quality and customization).
- **Advantage:** Frost & Flour's focus on "custom" and "homemade" positions them as a premium, artisan choice.

**7. Recommended Brand Voice & Tone**
- **Tone:** Warm, inviting, celebratory, trustworthy, and locally rooted.
- **Style:** Visually descriptive, enthusiastic about celebrations, emphasizing care and quality.

**8. Core Customer Pain Points Addressed**
- "Store-bought cakes taste stale and artificial." (Solved by: Fresh, homemade promise)
- "I can't find a bakery in Gadag that can do modern Pinterest-style designs." (Solved by: Custom & Minimal cake offerings)
- "I don't have time to pick up the cake." (Solved by: Local delivery in Gadag)

## Optimization Notes
- Ensure the input parameters are as detailed as possible to get a nuanced output.
- For AI models, the "Act as an expert..." role assignment significantly improves the strategic depth of the output.
- Avoid vague audience descriptions; prompt the AI to create specific personas if not provided.

## Related Prompts
- Next: 02-keyword-intent-mapper.md
