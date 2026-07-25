# Prompt 12: CTA Generator

## Purpose
Creates high-converting, context-specific Calls-to-Action (CTAs) for various placements throughout a blog post. It ensures readers are guided toward the desired business action (e.g., ordering, contacting) without feeling overly salesy.

## Position in Workflow
Twelfth step in the 13-step pipeline. Generates the final conversion elements that will be embedded into the completed blog post during the final assembly in step 13.

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `business_name` | String | Yes | Name of the business |
| `primary_offer` | String | Yes | What the business is selling (e.g., Custom Cakes) |
| `blog_topic` | String | Yes | The topic of the current post |
| `target_audience` | String | Yes | Who is reading the post |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| `ctas` | Markdown | 5-8 variations of CTAs categorized by placement |

## Prompt
```text
Act as a Conversion Rate Optimization (CRO) Copywriter. Create 5-8 highly effective Calls-to-Action (CTAs) for a blog post about "{{blog_topic}}".

Business: "{{business_name}}"
Primary Offer: "{{primary_offer}}"
Audience: "{{target_audience}}"

Generate CTAs for the following placements:
1. **Introductory Hook (Soft CTA):** A gentle nudge early in the article.
2. **Mid-Content Contextual (Value-driven):** Embedded naturally in the text offering a solution.
3. **Sidebar / Floating (Urgency/Offer):** Short, punchy, for visual banners.
4. **Conclusion (Hard CTA):** Direct, action-oriented close at the end of the post.
5. **WhatsApp Specific (Frictionless):** Designed specifically to get users to click a WhatsApp chat link.

Output format:
### Blog CTAs
**1. Introductory Hook:**
[Text]

**2. Mid-Content:**
[Text 1]
[Text 2]

**3. Sidebar:**
[Text]

**4. Conclusion:**
[Text]

**5. WhatsApp Link CTA:**
[Text]
```

## Example
### Input
- `business_name`: Frost & Flour
- `primary_offer`: Custom Homemade Cakes in Gadag
- `blog_topic`: 5 Trendy Anniversary Cake Designs
- `target_audience`: Husbands/Wives in Gadag looking for a special surprise

### Expected Result
### Blog CTAs

**1. Introductory Hook:**
*Planning a surprise they'll never forget? Browse our gallery of custom anniversary cakes crafted right here in Gadag.*

**2. Mid-Content:**
*Love the minimalist look? At Frost & Flour, we specialize in elegant, clean designs that taste as good as they look. Check out our minimalist cake flavor menu to start planning your perfect cake.*

*Don't see your dream design here? We completely customize every order. Send us your inspiration photo, and let's bake your vision to life!*

**3. Sidebar (Banner format):**
**Need an Anniversary Cake in Gadag?**
Fresh, homemade, and custom-designed for your special day. 
👉 **[Order Now - Limited Weekly Slots!]**

**4. Conclusion:**
*Your anniversary deserves more than a standard bakery cake. Treat your partner to a freshly baked, personalized masterpiece from Frost & Flour. We handle the baking and delivery in Gadag, so you can focus on celebrating. **Click here to book your cake today!***

**5. WhatsApp Link CTA:**
*Got a design in mind? Let's chat! Click here to WhatsApp us your ideas and get an instant quote for your custom anniversary cake.* 📲 **[Chat on WhatsApp]**

## Optimization Notes
- Use action verbs (Order, Discover, Send, Book, Get).
- Incorporate local elements (Gadag) to increase relevance and trust.
- Highlight the unique selling propositions (USPs) like "homemade" and "fresh" in the CTAs.

## Related Prompts
- Previous: `11-local-seo-optimizer.md`
- Next: `13-final-seo-blog-pack-generator.md`
