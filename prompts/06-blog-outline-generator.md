# Prompt 06: Blog Outline Generator

## Purpose
Creates a highly structured, SEO-optimized blog post outline using logical H1, H2, and H3 headers. It ensures the content satisfies user intent, targets featured snippets, and maps out internal linking strategies before writing begins.

## Position in Workflow
Step 06 in the pipeline. It takes the chosen title/keywords and structures them. This outline is the direct blueprint fed into the long-form writer (Step 07).

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Target Title | String | Yes | The finalized SEO title |
| Primary Keyword | String | Yes | Main keyword |
| Secondary/LSI Keywords | List | Yes | Related terms to include |
| Target Audience | String | Yes | Who the article is for |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| Content Outline | Markdown | H1-H3 structure with word count estimates, targeted keywords per section, and internal link ideas |

## Prompt
```text
Act as an SEO Content Architect. Create a comprehensive, logical outline for a blog post based on the provided inputs. Ensure the structure follows a "People-First" approach while optimizing for search engines.

Title: {{Target Title}}
Primary Keyword: {{Primary Keyword}}
Secondary Keywords: {{Secondary/LSI Keywords}}
Target Audience: {{Target Audience}}

Your Outline Must Include:
1. H1 (The Title)
2. H2s and H3s arranged in a logical flow (Introduction, Core Problem, Solutions/Guide, FAQs, Conclusion).
3. For EVERY heading (H2/H3), provide:
   - Target Word Count estimate.
   - The specific keywords to be naturally integrated into that section.
   - 1-2 bullet points on the core concept to cover.
4. A specific section designed to win a Google Featured Snippet (e.g., a bulleted list or a clear definition paragraph).
5. Suggestions for 2 Internal Links and where they should be placed.

Format the output clearly using Markdown headers and bullet points.
```

## Example
### Input
Title: Top 5 Custom Birthday Cakes Gadag Kids Will Love
Primary Keyword: custom birthday cakes Gadag
Secondary/LSI Keywords: fresh homemade cake, kids birthday themes, cake delivery Gadag, eggless birthday cake
Target Audience: Parents in Gadag looking for premium, safe, and visually appealing cakes for their children.

### Expected Result
**Blog Post Outline: Top 5 Custom Birthday Cakes Gadag Kids Will Love**

**H1: Top 5 Custom Birthday Cakes Gadag Kids Will Love**
- **Word Count:** 100 words (Introduction)
- **Keywords:** custom birthday cakes Gadag
- **Core Concept:** Hook the parents. Acknowledge that a child's birthday is a core memory and the cake is the centerpiece. Introduce Frost & Flour's commitment to quality.

**H2: Why Choose a Fresh Homemade Cake for Your Child?**
- **Word Count:** 200 words
- **Keywords:** fresh homemade cake
- **Core Concept:** Contrast commercial bakery cakes (preservatives, stale) with homemade ones. Emphasize health, taste, and safety for kids.

**H2: The Top 5 Custom Birthday Cake Themes in Gadag for 2024**
- **Word Count:** 50 words (Intro to list - *Optimized for Featured Snippet List*)
- **Keywords:** kids birthday themes
- **Core Concept:** A quick intro bulleting the 5 themes for snippet capture.

  **H3: 1. Superhero & Princess Fantasy Cakes**
  - **Word Count:** 150 words
  - **Core Concept:** Discuss vibrant colors, safe edible paints, and fondant figures.
  
  **H3: 2. Minimalist Pastel & Rainbow Cakes**
  - **Word Count:** 150 words
  - **Core Concept:** Discuss the trend of simple, elegant cakes that look great in photos.

  **H3: 3. Eggless Custom Creations**
  - **Word Count:** 150 words
  - **Keywords:** eggless birthday cake
  - **Core Concept:** Highlight that any theme can be made perfectly eggless without losing texture or taste.

  **H3: 4. Animal Safari & Jungle Themes**
  - **Word Count:** 150 words
  - **Core Concept:** Perfect for 1st and 2nd birthdays. Cute, engaging designs.

  **H3: 5. Interactive "Smash" Cakes**
  - **Word Count:** 150 words
  - **Core Concept:** Soft icing cakes specifically designed for toddlers to safely smash for photos.

**H2: How Frost & Flour Handles Cake Delivery in Gadag**
- **Word Count:** 150 words
- **Keywords:** cake delivery Gadag
- **Core Concept:** Explain the safe packaging and reliable local delivery process to remove parent anxiety.

**H2: Frequently Asked Questions**
- **Word Count:** 200 words
- **Core Concept:** Answer common local questions (e.g., How far in advance to order? Do you require a deposit?).

**H2: Conclusion & How to Order**
- **Word Count:** 100 words
- **Keywords:** custom birthday cakes Gadag
- **Core Concept:** Wrap up the excitement. Clear Call to Action (CTA) linking to the contact/order form.

**Internal Linking Strategy:**
1. **Link:** Anchor text "eggless birthday cake" in H3 (Section 3) linking to the *Eggless Cakes Category Page*.
2. **Link:** Anchor text "Contact us to order" in Conclusion linking to the *Contact/Order Form Page*.

## Optimization Notes
- Outlines prevent the AI from rambling in the writing phase (Step 07).
- Specifying word counts per section forces the writer prompt to elaborate or be concise where necessary.
- Explicitly designating a "Featured Snippet" section ensures technical SEO formatting is baked into the content structure.

## Related Prompts
- Previous: 05-meta-generator.md
- Next: 07-long-form-blog-writer.md
