# Prompt 10: Internal Linking Generator

## Purpose
Analyzes a blog post to generate strategic internal linking recommendations. It maps anchor text to target URLs, boosting page authority distribution (link equity) and keeping users engaged on the site.

## Position in Workflow
Tenth step in the 13-step pipeline. Relies on the content generated in steps 05-07 and the cluster strategy from step 09 to appropriately link the new article to existing site architecture.

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `blog_content` | String | Yes | The full text of the blog post being optimized |
| `existing_urls` | String | Yes | List of available pages/posts on the website to link to |
| `primary_keyword` | String | Yes | Main keyword of the current blog post |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| `link_recommendations` | Markdown | Table of suggested internal links with anchor text |
| `equity_notes` | Markdown | Brief explanation of link equity distribution |

## Prompt
```text
Act as an SEO Technical Specialist. Review the provided `blog_content` and recommend optimal internal link placements to the `existing_urls`. 

Current Blog Keyword: "{{primary_keyword}}"
Existing URLs to map:
{{existing_urls}}

Blog Content:
{{blog_content}}

1. Identify 4-6 natural integration points within the content to place internal links.
2. Provide exact, diverse anchor text (do not use "click here"). Use exact match, partial match, and contextual anchors.
3. Suggest the target URL for each anchor text.
4. Provide brief notes on why this link placement is valuable for user experience and link equity.

Output format:
### Internal Linking Recommendations
| Section/Context | Recommended Anchor Text | Target URL | Placement Rationale |
|-----------------|-------------------------|------------|---------------------|
| ... | ... | ... | ... |

### Link Equity Notes
[Brief explanation]
```

## Example
### Input
- `primary_keyword`: minimalist birthday cakes
- `existing_urls`: 
  - /order-custom-cake
  - /blog/bento-cakes-gadag
  - /blog/wedding-cake-guide
  - /flavors
- `blog_content`: "Minimalist cakes have taken the dessert world by storm, and at Frost & Flour in Gadag, we have embraced this elegant trend wholeheartedly. Our minimal cake designs feature clean lines, muted colour palettes, and understated beauty that lets the quality of our fresh, homemade ingredients shine through. Whether you are celebrating a milestone birthday or an intimate anniversary, a minimalist cake from Frost & Flour adds a touch of sophistication to any occasion in Gadag and surrounding areas."

### Expected Result
### Internal Linking Recommendations
| Section/Context | Recommended Anchor Text | Target URL | Placement Rationale |
|-----------------|-------------------------|------------|---------------------|
| Intro paragraph discussing small celebrations | trendy bento cakes | /blog/bento-cakes-gadag | Contextually relevant; drives traffic to a highly-converting, related product post. |
| "Choosing the right taste" section | our signature fresh cake flavors | /flavors | High user intent; guides readers directly to the menu they need to make a decision. |
| Conclusion paragraph | order your custom cake in Gadag | /order-custom-cake | Acts as a natural transition from informational intent to transactional intent. |
| Section on large vs. small events | multi-tier wedding cakes | /blog/wedding-cake-guide | Contrasting example that exposes users to high-ticket items. |

### Link Equity Notes
These links distribute authority from this informational blog post to our core money pages (`/order-custom-cake`, `/flavors`) while reinforcing the topical cluster relationship with the Bento Cakes post. The varied anchor text prevents over-optimization penalties.

## Optimization Notes
- Ensure anchor text flows naturally in the sentence.
- Avoid linking to the same URL multiple times in a short post.
- Prioritize linking to "money pages" (services/products) from high-traffic blog posts.

## Related Prompts
- Previous: `09-content-cluster-generator.md`
- Next: [11 — Local SEO Optimizer](11-local-seo-optimizer.md)
