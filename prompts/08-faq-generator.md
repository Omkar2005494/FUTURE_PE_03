# Prompt 08: FAQ Generator

## Purpose
Generates high-value, locally relevant Frequently Asked Questions (FAQs) based on real search queries (People Also Ask). It automatically formats these FAQs with JSON-LD schema.org markup to increase the chances of winning rich snippets in Google search results.

## Position in Workflow
Eighth step in the 13-step pipeline. Receives the finalized blog post content and target keywords from step 07. Feeds the FAQs and schema markup into the final assembly process (step 13).

## Inputs
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `business_name` | String | Yes | Name of the business (e.g., Frost & Flour) |
| `location` | String | Yes | Primary service area (e.g., Gadag, Karnataka) |
| `primary_keyword` | String | Yes | Main keyword of the blog post |
| `blog_topic` | String | Yes | Topic of the blog post |
| `services` | String | Yes | List of relevant services |

## Outputs
| Output | Format | Description |
|--------|--------|-------------|
| `faq_content` | Markdown | 8-12 conversational FAQ entries |
| `faq_schema` | JSON-LD | Valid schema.org FAQPage markup for the generated questions |

## Prompt
```text
Act as an SEO Specialist and Schema Markup Expert. Your task is to generate an FAQ section for a blog post about "{{blog_topic}}" targeting the keyword "{{primary_keyword}}". 

The business is "{{business_name}}" located in "{{location}}", providing: "{{services}}".

1. Generate 8-12 Frequently Asked Questions (FAQs) that local customers in {{location}} are actually searching for. Use "People Also Ask" style formatting.
2. Answer each question clearly, concisely (under 60 words per answer), and conversationally. Incorporate local references where natural.
3. Generate the corresponding valid JSON-LD `FAQPage` schema markup for all these questions and answers.

Output format:
### Frequently Asked Questions
[Q&A pairs in plain text]

### FAQ Schema Markup
[JSON-LD code block]
```

## Example
### Input
- `business_name`: Frost & Flour
- `location`: Gadag, Karnataka
- `primary_keyword`: custom birthday cakes Gadag
- `blog_topic`: How to Choose the Perfect Custom Birthday Cake
- `services`: Custom Cakes, Birthday Cakes, Local Delivery

### Expected Result
### Frequently Asked Questions

**Q: How much does a custom birthday cake cost in Gadag?**
A: At Frost & Flour, our custom birthday cakes in Gadag start at ₹800 for a basic 1/2 kg design. Prices vary based on complexity, flavors, and size. Contact us for a precise quote!

**Q: How far in advance should I order a birthday cake?**
A: We recommend ordering your custom birthday cake at least 3-5 days in advance to ensure we can perfectly craft your desired design and flavor.

**Q: Do you deliver birthday cakes in Gadag?**
A: Yes! Frost & Flour offers reliable, fresh cake delivery throughout Gadag and Gadag-Betageri. 

**Q: Can you make eggless custom birthday cakes?**
A: Absolutely. All our cake designs, including custom bento and tier cakes, can be made completely eggless using fresh, high-quality ingredients.

**Q: What are your most popular birthday cake flavors?**
A: Our Gadag customers love our signature Chocolate Truffle, Fresh Pineapple, and Red Velvet cakes. We also offer custom flavor combinations upon request.

**Q: Can I get a photo printed on my birthday cake?**
A: Yes, we provide high-quality, edible photo printing on our birthday cakes. Just send us the image when you place your order via WhatsApp.

**Q: Do you make bento cakes for birthdays?**
A: Yes, we make trendy, delicious bento cakes perfect for intimate birthday celebrations in Gadag.

**Q: How do I place an order with Frost & Flour?**
A: Ordering is easy! Just send us a WhatsApp message with your requirements, delivery date, and reference images, and we'll handle the rest.

### FAQ Schema Markup
```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [{
    "@type": "Question",
    "name": "How much does a custom birthday cake cost in Gadag?",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "At Frost & Flour, our custom birthday cakes in Gadag start at ₹800 for a basic 1/2 kg design. Prices vary based on complexity, flavors, and size. Contact us for a precise quote!"
    }
  }, {
    "@type": "Question",
    "name": "How far in advance should I order a birthday cake?",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "We recommend ordering your custom birthday cake at least 3-5 days in advance to ensure we can perfectly craft your desired design and flavor."
    }
  }, {
    "@type": "Question",
    "name": "Do you deliver birthday cakes in Gadag?",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "Yes! Frost & Flour offers reliable, fresh cake delivery throughout Gadag and Gadag-Betageri."
    }
  }, {
    "@type": "Question",
    "name": "Can you make eggless custom birthday cakes?",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "Absolutely. All our cake designs, including custom bento and tier cakes, can be made completely eggless using fresh, high-quality ingredients."
    }
  }, {
    "@type": "Question",
    "name": "What are your most popular birthday cake flavors?",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "Our Gadag customers love our signature Chocolate Truffle, Fresh Pineapple, and Red Velvet cakes. We also offer custom flavor combinations upon request."
    }
  }, {
    "@type": "Question",
    "name": "Can I get a photo printed on my birthday cake?",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "Yes, we provide high-quality, edible photo printing on our birthday cakes. Just send us the image when you place your order via WhatsApp."
    }
  }, {
    "@type": "Question",
    "name": "Do you make bento cakes for birthdays?",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "Yes, we make trendy, delicious bento cakes perfect for intimate birthday celebrations in Gadag."
    }
  }, {
    "@type": "Question",
    "name": "How do I place an order with Frost & Flour?",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "Ordering is easy! Just send us a WhatsApp message with your requirements, delivery date, and reference images, and we'll handle the rest."
    }
  }]
}
</script>
```

## Optimization Notes
- Ensure answers do not contain promotional fluff that breaks Schema.org guidelines; keep them informational.
- Prompt the model to validate the JSON-LD to prevent syntax errors.
- Limit answers to 40-60 words to optimize for Google's featured snippets.

## Related Prompts
- Previous: [07 — Long-form Blog Writer](07-long-form-blog-writer.md)
- Next: [09 — Content Cluster Generator](09-content-cluster-generator.md)
