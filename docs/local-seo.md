# Local SEO for Small Businesses

## Introduction
Local SEO is the process of optimizing your online presence to attract more business from relevant local searches. For a brick-and-mortar or locally-delivering business like **Frost & Flour** in Gadag, Karnataka, Local SEO is vastly more important than broad, global SEO. 

When someone searches "custom cakes near me," Google uses location data to serve results. The goal is to dominate the "Local Pack" (the map and three business listings shown at the top of local searches).

## Google Business Profile (GBP) Optimization
Your Google Business Profile (formerly GMB) is the crown jewel of Local SEO. 
- **Claim and Verify:** Ensure you own the listing.
- **Accurate Category:** Select "Cake Shop" or "Bakery".
- **High-Quality Photos:** Upload images of Birthday Cakes, Anniversary Cakes, and the storefront (or kitchen, if a home bakery). Update these weekly.
- **Operating Hours:** Keep them accurate, especially around holidays.

## NAP Consistency
NAP stands for **Name, Address, Phone Number**. 
Search engines cross-reference this information across the web to verify your legitimacy. If your GBP says "Frost & Flour", your Facebook says "Frost and Flour Bakery", and a local directory says "Frost Flour Homemade Cakes", it creates confusion. Ensure exact consistency everywhere.

## Local Keywords and Geo-Modifiers
Content must explicitly signal your location.
- Instead of targeting "Bento Cakes," target "Bento Cakes in Gadag."
- Include geo-modifiers in your H1 tags, title tags, and meta descriptions.
- Mention local landmarks or neighborhoods if relevant (e.g., "Delivering fresh homemade cakes across Gadag town").

## Local Schema Markup (JSON-LD)
Schema markup is code that tells search engines exactly what your business is. For Frost & Flour, implementing `LocalBusiness` schema is mandatory. It explicitly provides Google with your coordinates, opening hours, and business type in a machine-readable format.

*Example snippet logic:*
```json
{
  "@context": "https://schema.org",
  "@type": "Bakery",
  "name": "Frost & Flour",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Gadag",
    "addressRegion": "Karnataka"
  },
  "servesCuisine": "Custom Homemade Cakes"
}
```

## Citation Building
Citations are online mentions of your NAP data. Building citations in reputable directories (Justdial, Sulekha, Yelp, local Gadag business directories) improves your local authority.

## Reviews Strategy
Reviews are a massive ranking factor for the Local Pack.
- **Proactive Solicitation:** Send a WhatsApp message with a direct GBP review link a day after delivering a Wedding Cake.
- **Respond to ALL Reviews:** Thank customers for positive reviews, and professionally address negative ones. This shows Google (and future customers) that the business is active and cares.

## Further Reading
- [SEO Fundamentals](seo-fundamentals.md)
- [Search Intent](search-intent.md)
- [Keyword to Intent Mapping](keyword-intent-mapping.md)
