# Supported Models

This toolkit is designed to be model-agnostic, but performance varies based on the underlying capabilities of the AI model. 

*Disclaimer: We make no unsupported performance claims. Results may vary based on model updates and specific prompt parameters.*

## Compatibility Matrix

| Feature / Model | GPT-5.5 | Claude Opus 4.6 | Claude Sonnet 4.6 | Gemini 3.1 Pro |
| :--- | :---: | :---: | :---: | :---: |
| Instruction Following | Excellent | Excellent | Very Good | Excellent |
| Long Context Window | Yes | Yes | Yes | Yes (Massive) |
| SEO Formatting | Excellent | Excellent | Excellent | Very Good |
| Nuanced Tone | Very Good | Excellent | Excellent | Good |

## Model Recommendations

### GPT-5.5
- **Strengths**: Exceptional at following rigid structural instructions and generating precise JSON outputs.
- **Recommended Use Cases**: Outlining, structural generation, and final SEO metadata extraction.
- **Configuration Tips**: Set a low temperature (0.2-0.4) for structural tasks to prevent deviation.

### Claude Opus 4.6
- **Strengths**: Unmatched nuance, natural language flow, and human-like tone.
- **Recommended Use Cases**: Drafting the actual blog sections, writing engaging intros/outros.
- **Configuration Tips**: Can handle complex multi-step instructions within a single prompt effectively.

### Claude Sonnet 4.6
- **Strengths**: Fast inference and excellent balance of speed and quality.
- **Recommended Use Cases**: Ideation, rapid keyword clustering, and editing tasks.
- **Configuration Tips**: Ideal for the iterative brainstorming phases.

### Gemini 3.1 Pro
- **Strengths**: Massive context window and excellent retrieval capabilities.
- **Recommended Use Cases**: Feeding in large amounts of background information or analyzing existing competitor content.
- **Configuration Tips**: Use when providing extensive source material as part of the context.
