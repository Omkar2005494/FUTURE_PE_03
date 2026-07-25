# Prompt 11: Local SEO Optimizer

## Purpose
Injects local SEO signals into generic or semi-optimized blog content. It adds geographic modifiers, prepares LocalBusiness schema, and suggests Google Business Profile (GBP) synergies to ensure the content ranks in local map packs and localized organic results.

## Position in Workflow
Eleventh step in the 13-step pipeline. Acts as an enhancement layer over the generated blog content (step 07), refining it specifically for local search dominance.

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `business_name` | String | Yes | Name of the business |
| `primary_location` | String | Yes | Main city/region (e.g., Gadag) |
| `secondary_locations` | String | No | Nearby areas (e.g., Gadag-Betageri, Hubli) |
| `blog_content` | String | Yes | Unoptimized blog post content |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| `optimized_content` | Markdown | The blog post updated with local keywords and NAP references |
| `local_schema` | JSON-LD | LocalBusiness schema markup customized for the post context |
| `gbp_post` | String | A suggested Google Business Profile update post linking to the blog |

## Prompt
```text
Act as a Local SEO Expert. I have a blog post that needs to be optimized for local search visibility.

Business: "{{business_name}}"
Primary Location: "{{primary_location}}"
Secondary Locations: "{{secondary_locations}}"

Original Content:
{{blog_content}}

Tasks:
1. **Content Optimization**: Rewrite key sections of the content to naturally include the primary and secondary locations. Add a localized introductory hook and a concluding paragraph that includes the business NAP (Name, Address, Phone Number) seamlessly.
2. **Local Schema**: Generate valid JSON-LD `LocalBusiness` schema markup that highlights the business location, services, and areas served, relevant to this blog topic.
3. **Google Business Profile (GBP) Post**: Write a short, engaging 75-word update for GBP that promotes this new blog post, including local hashtags and a Call to Action.

Output format:
### Localized Content Revisions
[Show Before & After for 2-3 key paragraphs, plus the new localized conclusion]

### Local Schema Markup
[JSON-LD code block]

### Suggested GBP Post
[Post text]
```

## Example
### Input
- `business_name`: Frost & Flour
- `primary_location`: Gadag
- `secondary_locations`: Gadag-Betageri, Karnataka
- `blog_content`: "When looking for a custom cake, you want fresh ingredients and beautiful designs. A custom cake makes any birthday special. Order your cake today for the best experience."

### Expected Result
### Localized Content Revisions

**Before (Intro):** "When looking for a custom cake, you want fresh ingredients and beautiful designs. A custom cake makes any birthday special."
**After (Intro):** "When looking for the perfect custom cake in Gadag, you want a baker who prioritizes fresh ingredients and stunning, personalized designs. Whether you're celebrating in the heart of Gadag or across Gadag-Betageri, a homemade custom cake from Frost & Flour makes any birthday truly unforgettable."

**Added Conclusion (NAP Integration):** 
"Ready to make your next celebration extraordinary? At Frost & Flour, we take pride in baking Gadag's most delicious custom cakes. From intricate wedding tiers to trendy bento boxes, we deliver freshness straight to your door. 
**Visit us or order online:**
Frost & Flour - Custom Homemade Cakes
Serving Gadag & Gadag-Betageri, Karnataka
Order via WhatsApp: +91 98765 43210"

### Local Schema Markup
```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Bakery",
  "name": "Frost & Flour",
  "image": "https://www.frostandflour.com/logo.jpg",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Gadag",
    "addressRegion": "Karnataka",
    "addressCountry": "IN"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 15.4300,
    "longitude": 75.6300
  },
  "areaServed": ["Gadag", "Gadag-Betageri"],
  "servesCuisine": "Custom Cakes, Bakery",
  "telephone": "+91-98765-43210",
  "priceRange": "₹₹"
}
</script>
```

### Suggested GBP Post
Looking for the perfect custom birthday cake in Gadag? 🎂 At Frost & Flour, we specialize in fresh, homemade cakes designed exactly how you want them! Check out our latest blog post to see our newest custom designs and learn how to choose the perfect flavor for your next celebration. Click below to read the guide! 👇
#Gadag #GadagBakery #CustomCakesGadag #FrostAndFlour
[Learn More About Our Custom Cakes](https://frostandflour.in/custom-cakes-gadag)

## Optimization Notes
- Do not keyword stuff the locations; ensure it reads naturally.
- Ensure the NAP details generated match the actual real-world data exactly to maintain local citation consistency.

## Related Prompts
- Previous: `10-internal-linking-generator.md`
- Next: [12 — CTA Generator](12-cta-generator.md)
