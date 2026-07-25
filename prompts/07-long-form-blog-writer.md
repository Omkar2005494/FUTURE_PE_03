# Prompt 07: Long-Form Blog Writer

## Purpose
Transforms the structured outline (Step 06) into a complete, high-quality, SEO-optimized blog post. This prompt enforces strict brand tone, formatting rules, keyword density, and readability standards to ensure the final output is ready for publishing.

## Position in Workflow
Step 07 in the pipeline. It consumes the outline, keywords, and business profile, producing the final text asset that will be reviewed and published.

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Content Outline | Text/Markdown | Yes | The H1-H3 outline from Step 06 |
| Business Tone | String | Yes | E.g., Warm, professional, local |
| Target Audience | String | Yes | The reader profile |
| Word Count Goal | Integer | Yes | E.g., 1500 words |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| Full Blog Post | Markdown | A complete, formatted, keyword-rich article |

## Prompt
```text
Act as an Elite SEO Content Writer and Industry Expert. Your task is to write a comprehensive, highly engaging, and SEO-optimized blog post based EXACTLY on the provided outline.

Word Count Goal: {{Word Count Goal}}
Target Audience: {{Target Audience}}
Brand Tone/Voice: {{Business Tone}}

Outline to Follow:
{{Content Outline}}

Writing Guidelines & Constraints:
1. Pacing & Readability: Write in short paragraphs (max 3-4 sentences). Use bullet points, bold text for emphasis, and transition words between paragraphs. Aim for an 8th-grade reading level.
2. Tone: Adhere strictly to the defined Brand Tone. Speak directly to the Target Audience using words like "you" and "your".
3. SEO Rules: Integrate the keywords assigned to each section in the outline naturally. DO NOT keyword stuff. Keyword density should feel organic (around 1-2%).
4. Hook & Conclusion: The introduction must use a PAS (Problem-Agitation-Solution) framework hook. The conclusion must have a strong, clear Call to Action.
5. Formatting: Output the final article in clean Markdown format with proper H1, H2, and H3 tags. Add placeholder text for images in this format: `[Image Suggestion: Describe the image, Alt Text: "seo keyword alt text"]`.

Write the complete article now, expanding deeply on the core concepts in the outline to hit the word count goal. Focus on quality, local relevance, and providing real value.
```

## Example
### Input
Content Outline: [The complete outline generated in Example 06]
Business Tone: Warm, inviting, celebratory, trustworthy, and locally rooted in Gadag.
Target Audience: Parents in Gadag.
Word Count Goal: 1000 words

### Expected Result
*(Note: Excerpt provided for brevity, actual output would be the full 1000 words)*

# Top 5 Custom Birthday Cakes Gadag Kids Will Love

Planning your child's birthday party can be stressful, but seeing their eyes light up when they spot their dream cake makes it all worth it. As parents, we want everything to be perfect—from the decorations to the dessert. But finding a cake that looks amazing *and* tastes delicious isn't always easy. 

If you've been disappointed by dry, commercial cakes in the past, you're not alone. That's why at Frost & Flour, we've dedicated ourselves to baking the finest **custom birthday cakes Gadag** has to offer. We combine spectacular designs with fresh, homemade taste to create the ultimate centerpiece for your child's big day.

## Why Choose a Fresh Homemade Cake for Your Child?

When it comes to feeding our kids, quality matters. Many supermarket cakes rely on artificial preservatives and pre-made mixes to extend shelf life. While they might look colorful, the taste often falls flat, leaving behind a heavy, artificial aftertaste. 

Choosing a **fresh homemade cake** means choosing real ingredients: pure butter, fresh cream, and quality chocolate. At Frost & Flour, we bake to order. This means your cake isn't sitting on a shelf for days; it's crafted specifically for your celebration. Not only is it a safer, healthier choice for little ones, but the soft, moist texture is completely unmatched by commercial bakeries.

*[Image Suggestion: A beautiful, moist slice of homemade chocolate cake with fresh cream. Alt Text: "fresh homemade chocolate custom birthday cake slice in Gadag"]*

## The Top 5 Custom Birthday Cake Themes in Gadag for 2024

If you're looking for inspiration, here are the top 5 requested kids birthday themes in Gadag right now:
*   Superhero & Princess Fantasy
*   Minimalist Pastel & Rainbow
*   Eggless Custom Creations
*   Animal Safari & Jungle Themes
*   Interactive "Smash" Cakes

### 1. Superhero & Princess Fantasy Cakes
Every child has a hero. Whether they want to swing like Spider-Man or rule a frozen kingdom, we bring their imagination to life. We use vibrant, safe edible colors and hand-crafted fondant figures to create cakes that double as edible art. 

### 3. Eggless Custom Creations
Dietary preferences shouldn't limit design! If your family prefers vegetarian options, you'll be thrilled to know we bake the most delicious **eggless birthday cake** options in town. Our eggless sponges are incredibly soft and can be adapted to any of our custom themes, ensuring nobody misses out on the fun or the flavor.

*(... Continues through the rest of the outline ...)*

## Conclusion & How to Order

Your child's birthday only comes once a year, and the cake is a memory they'll cherish in photos forever. Don't settle for ordinary when you can have extraordinary. 

Ready to design a masterpiece? Let's bake something special together. Contact Frost & Flour today to discuss your ideas and book the best **custom birthday cakes Gadag** has to offer! 

**[Click Here to Order Your Custom Cake Today]**

## Optimization Notes
- Providing the exact outline as input is critical; otherwise, the AI will invent its own structure, often missing the SEO goals set in earlier steps.
- The constraint "max 3-4 sentences per paragraph" forces the AI out of its natural habit of writing massive walls of text, drastically improving web readability.
- Image placeholders with alt text suggestions are a highly valuable addition, making the job of the web publisher much easier.

## Related Prompts
- Previous: 06-blog-outline-generator.md
- Next: [08 — FAQ Generator](08-faq-generator.md)
