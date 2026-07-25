# Quick Start Guide: AI SEO Content Generator

Generate a production-ready, highly optimized SEO blog pack in just 5 steps.

## The 5-Step Workflow

### Step 1: Define Your Business
Before running any prompts, you must define the core context. Use the **Custom Business Template** (`examples/custom-business-template.md`) to establish your business name, location, target audience, and unique selling propositions (USPs).

### Step 2: Run the Business Analyzer Prompt
*   **Prompt File:** `prompts/01-business-analyzer.md`
*   **Action:** Paste your Business Definition into the prompt.
*   **Output:** You will receive a comprehensive market analysis, persona breakdown, and SWOT analysis. This output acts as the "brain" for all subsequent prompts.

### Step 3: Run the Keyword Research Prompt
*   **Prompt File:** `prompts/02-keyword-research.md`
*   **Action:** Feed the Business Analyzer output into this prompt.
*   **Output:** A prioritized list of primary, secondary, and long-tail keywords clustered by search intent. Pick ONE primary keyword for your first blog post.

### Step 4: Run the Blog Writer Prompt (The Core Content)
*   **Prompt File:** `prompts/05-seo-blog-writer.md`
*   **Action:** Provide the chosen Primary Keyword, Target Audience (from Step 2), and Business Details.
*   **Output:** A 2000+ word, highly engaging, and structured blog post.

### Step 5: Assemble with the Final Pack Prompt
*   **Prompt File:** `prompts/10-final-pack-assembler.md`
*   **Action:** Input the Blog Post (Step 4), Meta Tags (Prompt 04), and FAQs (Prompt 06).
*   **Output:** A single, ready-to-publish Markdown file containing metadata, content, schema markup, and internal linking instructions.

---

## Copy-Paste Example: "The Daily Grind Coffee Shop"

If you don't have a business ready, use this fictional coffee shop to test the workflow.

**Input for Step 1 (Business Definition):**
```text
Business Name: The Daily Grind
Industry: Specialty Coffee Shop & Bakery
Location: Austin, Texas (South Congress area)
Services: Single-origin espresso, pour-over coffee, fresh vegan pastries, free high-speed Wi-Fi.
USPs: Ethical sourcing direct from farmers, fastest Wi-Fi on South Congress, exclusively vegan baked goods.
Target Audience: Remote workers, college students, vegan foodies, specialty coffee nerds.
```

Take this block of text, paste it into the `01-business-analyzer.md` prompt, and watch the system build your SEO foundation!
