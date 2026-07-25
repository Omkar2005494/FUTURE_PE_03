# The AI Prompt Workflow

## Introduction
Generating high-quality SEO content requires more than a single prompt. If you ask an AI to simply "Write a blog post about cakes," you will get generic, hallucinated, and unoptimized output. 

This toolkit uses a **13-Step Modular Prompt Workflow**. By chaining prompts together sequentially, the output of one step becomes the context for the next. This ensures that every piece of content generated for **Frost & Flour** is deeply researched, structurally sound, and perfectly aligned with search intent.

## The 13-Step Workflow

1.  **Business Profile Setup:** Defining "Frost & Flour, Gadag", USPs (Custom, Homemade, Minimal), and target audience.
2.  **Seed Keyword Generation:** Brainstorming initial broad topics (e.g., "Birthday Cakes").
3.  **Keyword Expansion & Intent Mapping:** Expanding seeds into long-tail keywords and assigning intent (Informational, Transactional, etc.).
4.  **Cluster Strategy Creation:** Grouping keywords into Pillar and Cluster architectures.
5.  **Competitor Content Analysis:** (Simulated) Identifying gaps in existing local content.
6.  **Blog Outline Generation:** Creating the H1-H3 structure based on the assigned intent.
7.  **Introduction Drafting:** Writing a highly engaging APP-format hook.
8.  **Body Section Drafting (Iterative):** Drafting content section by section to maintain depth and avoid AI fatigue.
9.  **FAQ Generation:** Creating optimized FAQs for rich snippets.
10. **Conclusion & CTA Drafting:** Writing the closing summary and conversion trigger.
11. **Meta Data Generation:** Creating Title Tags, Meta Descriptions, and URL slugs.
12. **Internal Link Mapping:** Suggesting anchor text and target URLs within the cluster.
13. **Final Review & Assembly:** Compiling the pieces and running an automated SEO evaluation.

## Workflow Execution Flowchart

```mermaid
flowchart TD
    A[1. Business Profile] --> B[2. Seed Keywords]
    B --> C[3. Intent Mapping]
    C --> D[4. Cluster Strategy]
    
    D -->|For each article| E[6. Outline Generation]
    
    E --> F[7. Intro Draft]
    E --> G[8. Body Drafts]
    E --> H[9. FAQ Gen]
    E --> I[10. Conclusion & CTA]
    
    F --> K[11. Meta Data]
    G --> K
    H --> K
    I --> K
    
    K --> L[12. Internal Links]
    L --> M[13. Final Review]
```

## Parallel vs. Sequential Execution
- **Sequential Execution:** Steps 6 through 10 *must* be run sequentially for a single article because the AI needs the Outline (Step 6) to write the Body (Step 8). 
- **Parallel Execution:** Once the Cluster Strategy (Step 4) is defined, you can theoretically run the article generation pipeline (Steps 6-13) in parallel for multiple different articles in the cluster, saving significant time.

## Workflow Customization
While this workflow is tailored for Frost & Flour (a local bakery), the architecture is business-agnostic. By simply modifying Step 1 (Business Profile), this exact 13-step chain can be used for a plumber in London, a SaaS company in Silicon Valley, or an accountant in Mumbai.

## Further Reading
- [Prompt Engineering Basics](prompt-engineering.md)
- [Evaluating AI Content](evaluation.md)
- [Future Improvements](future-improvements.md)
