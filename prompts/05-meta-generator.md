# Prompt 05: Meta Description Generator

## Purpose
Generates high-converting meta descriptions that pair perfectly with the SEO titles. The focus is on summarizing the content value, integrating keywords naturally, and including a strong Call to Action (CTA) to drive clicks from the Search Engine Results Page (SERP).

## Position in Workflow
Step 05 in the pipeline. It pairs with the title selected from Step 04 to complete the meta data package before moving into structural outlining (Step 06).

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Selected Title | String | Yes | The finalized SEO title |
| Primary Keyword | String | Yes | The main keyword |
| Secondary Keywords | List | Optional | Related keywords to include naturally |
| Business Value/Offer | String | Yes | E.g., Free delivery, fresh ingredients |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| Meta Data Package | Markdown | Title, Meta Description (with char count), and SERP Preview |

## Prompt
```text
Act as a Conversion Rate Optimization (CRO) and SEO expert. Write an engaging meta description for the provided blog post title.

Selected Title: {{Selected Title}}
Primary Keyword: {{Primary Keyword}}
Secondary Keywords: {{Secondary Keywords}}
Business Value/Offer: {{Business Value/Offer}}

Rules for the Meta Description:
1. Must be between 150-160 characters long.
2. Must include the Primary Keyword naturally.
3. If possible, include 1 Secondary Keyword without keyword stuffing.
4. Must clearly state the value to the reader.
5. Must end with a clear Call to Action (CTA) (e.g., "Order now", "Read more", "Book today").

Provide 3 options for the meta description. Include character counts for each. 
Finally, display a simulated Google SERP snippet using the Title and your best Meta Description.
```

## Example
### Input
Selected Title: Top 5 Custom Birthday Cakes Gadag Kids Will Love
Primary Keyword: Custom birthday cakes Gadag
Secondary Keywords: fresh homemade cake, cake delivery Gadag
Business Value/Offer: Frost & Flour uses 100% fresh ingredients and offers local delivery in Gadag.

### Expected Result
**Meta Description Options:**

**Option 1 (Focus on Quality & Local):**
Looking for the best custom birthday cakes Gadag has to offer? Frost & Flour bakes fresh homemade cakes with local delivery. Order your dream cake today! (157 characters)

**Option 2 (Focus on Kids & Joy):**
Make their day special with stunning custom birthday cakes Gadag! We use fresh ingredients for safe, delicious kid's cakes. View our top 5 designs now. (154 characters)

**Option 3 (Direct & Transactional):**
Discover beautiful custom birthday cakes Gadag! From minimal to themes, Frost & Flour offers fresh homemade cakes with fast cake delivery Gadag. Book now! (158 characters)

**Simulated SERP Preview:**

**Top 5 Custom Birthday Cakes Gadag Kids Will Love**
*Frost & Flour | https://www.frostandflour.com/custom-birthday-cakes-gadag*
Looking for the best **custom birthday cakes Gadag** has to offer? Frost & Flour bakes fresh homemade cakes with local delivery. Order your dream cake today!

## Optimization Notes
- Like titles, exact character counts (150-160) are hard for LLMs. Asking for three options usually yields at least one perfectly sized description.
- The SERP preview is excellent for visual context, helping users quickly judge the flow from Title -> URL -> Description.
- Ensure the prompt explicitly demands a CTA; AI often writes passive summaries without a prompt for action.

## Related Prompts
- Previous: 04-seo-title-generator.md
- Next: 06-blog-outline-generator.md
