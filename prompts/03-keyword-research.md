# Prompt 03: Keyword Research Generator

## Purpose
This prompt performs simulated keyword research, generating primary, secondary, and long-tail keywords based on the business's intent map. It provides actionable keyword clusters with estimated search volumes and difficulty scores to guide content creation.

## Position in Workflow
Step 03 in the 13-step pipeline. It takes the intent map and business profile (Steps 1 & 2) and generates the actual keywords that will be used for title generation (Step 4) and content writing.

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Business Context | String | Yes | Summary of the business and location |
| Target Service | String | Yes | The specific service/topic to generate keywords for |
| Target Intent | String | Yes | E.g., Transactional, Informational |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| Keyword Clusters | Markdown Table | Lists of primary, secondary, and long-tail keywords with volume/difficulty estimates |

## Prompt
```text
Act as a Master SEO Specialist and Keyword Researcher. Your task is to generate a comprehensive, highly targeted keyword cluster for a specific service.

Business Context: {{Business Context}}
Target Service: {{Target Service}}
Target Intent: {{Target Intent}}

Using your expertise, brainstorm a realistic list of keywords that potential customers would use. Organize the output into three categories:
1. Primary Keyword (The absolute best, highest-value target phrase)
2. Secondary Keywords (3-5 supporting phrases and synonyms)
3. Long-Tail Keywords (5-7 highly specific, lower volume but high-conversion phrases)

For each keyword, provide:
- Estimated Search Volume (Low, Medium, High)
- Keyword Difficulty (Low, Medium, High)
- User Intent (Informational, Navigational, Commercial, Transactional)

Format the output as a Markdown table. After the table, write a brief strategy note on how to deploy this specific keyword cluster on a webpage or blog post.
```

## Example
### Input
Business Context: Frost & Flour, a custom homemade cake business based in Gadag, Karnataka. They specialize in fresh ingredients and local delivery.
Target Service: Custom Birthday Cakes
Target Intent: Commercial & Transactional

### Expected Result
**Keyword Cluster: Custom Birthday Cakes (Gadag)**

| Keyword Type | Keyword Phrase | Est. Volume | Difficulty | User Intent |
|---|---|---|---|---|
| **Primary** | custom birthday cakes in Gadag | Medium | Low | Transactional |
| **Secondary** | homemade birthday cake Gadag | Medium | Low | Commercial / Trans. |
| **Secondary** | best birthday cake delivery Gadag | Low | Low | Transactional |
| **Secondary** | fresh cream birthday cakes Gadag | Low | Low | Commercial |
| **Long-Tail** | order custom theme birthday cake for kids in Gadag | Low | Low | Transactional |
| **Long-Tail** | eggless homemade birthday cake delivery in Gadag Karnataka | Low | Low | Transactional |
| **Long-Tail** | customized 1st birthday cake baker in Gadag | Low | Low | Transactional |
| **Long-Tail** | price of custom fondant birthday cakes in Gadag | Low | Low | Commercial |
| **Long-Tail** | order fresh fruit birthday cake online Gadag | Low | Low | Transactional |

**Deployment Strategy Note:**
For this cluster, create a dedicated "Custom Birthday Cakes" service page. Use the Primary Keyword ("custom birthday cakes in Gadag") in the H1, URL, and Meta Title. Naturally sprinkle the Secondary Keywords throughout the H2 subheadings and body paragraphs. Use the Long-Tail Keywords to create a localized FAQ section at the bottom of the page (e.g., "What is the price of custom fondant birthday cakes in Gadag?" and "Do you offer eggless homemade birthday cake delivery in Gadag, Karnataka?").

## Optimization Notes
- AI models cannot access live search volume data. Ensure the prompt asks for *estimates* (Low/Medium/High) based on general SEO principles (e.g., hyper-local long-tail is low volume, broad is high volume).
- Emphasize local modifiers in the prompt if the business is local, otherwise the model will generate generic keywords.
- Ask for long-tail variations specifically, as these are often where new sites can rank quickest.

## Related Prompts
- Previous: 02-keyword-intent-mapper.md
- Next: 04-seo-title-generator.md
