# Evaluating AI-Generated SEO Content

## Introduction
Relying blindly on AI to generate content is a recipe for SEO failure. AI models can hallucinate facts, write in a generic "robotic" tone, or fail to include the necessary keywords naturally. 

To ensure the content created for **Frost & Flour** actually ranks in Google and converts readers in Gadag into customers, every piece of output must go through a rigorous evaluation process.

## Quality Metrics for Evaluation

1.  **Readability Score:** Is the content easy to read? We aim for short sentences and simple vocabulary. High readability keeps bounce rates low.
2.  **Keyword Density:** Are the primary and secondary keywords included naturally? Keyword stuffing (e.g., "Buy birthday cakes Gadag birthday cakes") will lead to penalties.
3.  **Content Depth:** Does the article actually answer the user's query comprehensively? 
4.  **E-E-A-T Signals:** (Experience, Expertise, Authoritativeness, Trustworthiness). Does the content sound like it was written by an actual baker at Frost & Flour? Does it mention real techniques or local context?

## SEO Scoring Rubric

Use this table to evaluate the final output of the prompt workflow:

| Criteria | 0 Points (Fail) | 1 Point (Passable) | 2 Points (Excellent) |
| :--- | :--- | :--- | :--- |
| **Title & Meta** | Missing, too long, or no keywords. | Includes keyword, correct length. | Highly compelling, perfect length, drives CTR. |
| **Search Intent** | Misses the user's core question. | Answers the question basically. | Comprehensively solves the user's problem. |
| **Formatting** | Wall of text, incorrect H-tags. | Uses H2s and short paragraphs. | Perfect hierarchy, uses lists, bold text, and tables. |
| **Tone/Brand** | Sounds like a generic robot. | Mentions Frost & Flour. | Perfect brand voice, mentions Gadag, emphasizes "Homemade". |
| **Internal Links** | No links or spammy anchor text. | 1-2 links included. | 3+ highly relevant, contextually placed internal links. |

*Total Possible Score: 10/10. Any article scoring below 8 should be re-prompted or manually edited.*

## Manual Review Checklist
Even with a high rubric score, a human must perform a final check:
- [ ] **Fact Check:** Did the AI hallucinate a cake flavor Frost & Flour doesn't make?
- [ ] **Local Check:** Are the references to Gadag accurate and natural?
- [ ] **Plagiarism Check:** While AI content is generally unique, run it through Copyscape just in case.
- [ ] **Formatting Check:** Does the Markdown render correctly?

## Common AI Content Issues to Fix
- **"The Fluff Factor:"** AI loves to write introductory fluff like "In today's fast-paced world, cakes are a testament to our joy." Delete this. Get straight to the point.
- **Repetitive Transitions:** Watch out for overuse of words like "Furthermore," "Moreover," or "Delve into."

## Further Reading
- [The Prompt Workflow](prompt-workflow.md)
- [Best Practices](best-practices.md)
- [Blog Structure Anatomy](blog-structure.md)
