<a name="top"></a>

# AI SEO Blog & Content Cluster Generator for Business Websites

![AI SEO Blog & Content Cluster Generator](assets/banner.svg)

<p align="center">
  <a href="https://github.com/Omkar2005494/FUTURE_PE_03/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/Omkar2005494/FUTURE_PE_03" alt="License: MIT">
  </a>
  <a href="https://github.com/Omkar2005494/FUTURE_PE_03/pulls">
    <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen.svg" alt="PRs Welcome">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/Models-Agnostic-blue" alt="Model Agnostic">
  </a>
  <a href="https://github.com/Omkar2005494/FUTURE_PE_03/stargazers">
    <img src="https://img.shields.io/github/stars/Omkar2005494/FUTURE_PE_03" alt="GitHub Stars">
  </a>
  <a href="https://github.com/Omkar2005494/FUTURE_PE_03/issues">
    <img src="https://img.shields.io/github/issues/Omkar2005494/FUTURE_PE_03" alt="GitHub Issues">
  </a>
</p>

An advanced, model-agnostic prompt engineering framework designed to generate comprehensive, SEO-optimized content clusters and high-converting long-form blog posts for local businesses. This toolset leverages AI models like GPT-5.5, Claude Opus 4.6, Claude Sonnet 4.6, and Gemini 3.1 Pro to automate the entire SEO content lifecycle—from initial business analysis and keyword research to the final assembly of fully structured, localized, and intent-driven blog packs.

## 📋 Table of Contents
- [✨ Features](#-features)
- [🏗️ Architecture](#️-architecture)
- [🧠 Prompt Engineering Overview](#-prompt-engineering-overview)
- [📊 SEO Strategy](#-seo-strategy)
- [📁 Repository Structure](#-repository-structure)
- [🚀 Quick Start / Usage](#-quick-start--usage)
- [📋 Prompt Library](#-prompt-library)
- [📄 Example Output](#-example-output)
- [📚 Documentation](#-documentation)
- [🗺️ Roadmap](#️-roadmap)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)
- [🙏 Acknowledgements](#-acknowledgements)

---

## ✨ Features

- 🎯 **Intent-Driven Architecture:** Maps keywords and content to specific stages of the user journey.
- 🔗 **Pillar-Cluster Strategy:** Automatically designs logical content clusters with optimized internal linking.
- 🏪 **Hyper-Local SEO:** Tailors content, meta tags, and schema markup for localized search dominance.
- 🧩 **Modular Prompt Chaining:** 13 highly specialized prompts that feed into one another for maximum output quality.
- 🤖 **Model Agnostic:** Tested and optimized for the latest flagship AI models (GPT, Claude, Gemini).
- 📊 **Comprehensive Business Analysis:** Extracts USPs, target audience demographics, and competitive advantages.
- 📝 **Long-Form Generation:** Produces in-depth, structured blog posts ranging from 1500 to 2500+ words.
- 🔍 **Advanced Keyword Research:** Identifies primary, secondary, and long-tail semantic keywords.
- 🏷️ **Meta & Title Optimization:** Generates click-worthy titles and meta descriptions within character limits.
- ❓ **FAQ Schema Generation:** Creates contextually relevant FAQs ready for schema markup integration.
- 📣 **Contextual CTAs:** Designs compelling calls-to-action that align with search intent and business goals.

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A([01. Business Analysis]) --> B([02. Keyword Intent Mapping])
    B --> C([03. Keyword Research])
    C --> D([04. SEO Title Generation])
    D --> E([05. Meta Generation])
    E --> F([06. Blog Outline])
    F --> G([07. Long-form Blog Writing])
    G --> H([08. FAQ Generation])
    H --> I([09. Content Cluster])
    I --> J([10. Internal Linking])
    J --> K([11. Local SEO])
    K --> L([12. CTA Generation])
    L --> M(((13. Final SEO Blog Pack)))
    
    classDef step fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef final fill:#e1f5fe,stroke:#0288d1,stroke-width:3px;
    class A,B,C,D,E,F,G,H,I,J,K,L step;
    class M final;
```

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🧠 Prompt Engineering Overview

This repository utilizes a **Modular Prompt Chaining** approach. Rather than relying on a single monolithic prompt, the workflow is broken down into 13 specialized tasks. Each prompt acts as a discrete function, taking the output of the previous step as its input. This design drastically reduces hallucinations, maintains context over long generation cycles, and ensures each aspect of the SEO content (from meta descriptions to internal links) is handled with expert-level precision.

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📊 SEO Strategy

The core SEO philosophy embedded within these prompts revolves around three pillars:
1. **Content Clusters:** Building topical authority by organizing content into comprehensive pillar pages supported by specific cluster blogs.
2. **Search Intent Alignment:** Ensuring every piece of content satisfies the specific informational, navigational, commercial, or transactional intent of the searcher.
3. **Local SEO Dominance:** Integrating location-specific keywords, local landmarks, and structured data to capture high-intent local traffic (e.g., custom cakes in Gadag, Karnataka).

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📁 Repository Structure

```text
FUTURE_PE_03/
├── .editorconfig
├── .gitattributes
├── .github/
│   ├── FUNDING.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── CHANGELOG.md
├── CITATION.cff
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── FAQ.md
├── LICENSE
├── PROJECT_STRUCTURE.md
├── README.md
├── ROADMAP.md
├── SECURITY.md
├── SUPPORTED_MODELS.md
├── assets/
│   ├── banner.svg
│   ├── blog-generation.svg
│   ├── content-cluster.svg
│   ├── evaluation-pipeline.svg
│   ├── keyword-flow.svg
│   ├── logo.svg
│   ├── repository-architecture.svg
│   ├── roadmap.svg
│   ├── search-intent.svg
│   └── seo-workflow.svg
├── diagrams/
│   ├── blog-generation-workflow.md
│   ├── content-cluster-architecture.md
│   ├── content-lifecycle.md
│   ├── documentation-map.md
│   ├── keyword-research-pipeline.md
│   ├── prompt-workflow.md
│   ├── repository-architecture.md
│   ├── roadmap-diagram.md
│   ├── search-intent-flow.md
│   └── seo-generation-pipeline.md
├── docs/
│   ├── best-practices.md
│   ├── blog-structure.md
│   ├── content-clusters.md
│   ├── evaluation.md
│   ├── future-improvements.md
│   ├── internal-linking.md
│   ├── keyword-intent-mapping.md
│   ├── limitations.md
│   ├── local-seo.md
│   ├── prompt-engineering.md
│   ├── prompt-workflow.md
│   ├── search-intent.md
│   └── seo-fundamentals.md
├── examples/
│   ├── custom-business-template.md
│   ├── frost-and-flour-walkthrough.md
│   └── quick-start.md
├── outputs/
│   ├── 01-business-analysis.md
│   ├── 02-keyword-research.md
│   ├── 03-seo-outline.md
│   ├── 04-meta-tags.md
│   ├── 05-full-blog-post.md
│   ├── 06-faq-section.md
│   ├── 07-internal-links.md
│   ├── 08-content-cluster.md
│   ├── 09-local-seo-version.md
│   └── 10-complete-seo-blog-pack.md
└── prompts/
    ├── 01-business-analyzer.md
    ├── 02-keyword-intent-mapper.md
    ├── 03-keyword-research.md
    ├── 04-seo-title-generator.md
    ├── 05-meta-generator.md
    ├── 06-blog-outline-generator.md
    ├── 07-long-form-blog-writer.md
    ├── 08-faq-generator.md
    ├── 09-content-cluster-generator.md
    ├── 10-internal-linking-generator.md
    ├── 11-local-seo-optimizer.md
    ├── 12-cta-generator.md
    └── 13-final-seo-blog-pack-generator.md
```

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🚀 Quick Start / Usage

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Omkar2005494/FUTURE_PE_03.git
   cd FUTURE_PE_03
   ```
2. **Select an AI Model:** Open your preferred LLM interface (e.g., ChatGPT, Claude, Gemini).
3. **Fill the Business Template:** Use the `examples/custom-business-template.md` to define your core business details.
4. **Execute the Pipeline:** Begin with `prompts/01-business-analyzer.md` and sequentially feed the outputs into the subsequent prompts (02 through 13).
5. **Review and Publish:** Assemble the final content pack generated by step 13, review for brand voice, and publish to your CMS.

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📋 Prompt Library

All prompts are located in the [`prompts/`](prompts/) directory.

| # | Name | Purpose |
|---|---|---|
| 01 | [Business Analyzer](prompts/01-business-analyzer.md) | Analyze business profile, audience, and USPs |
| 02 | [Keyword Intent Mapper](prompts/02-keyword-intent-mapper.md) | Map services to search intent categories |
| 03 | [Keyword Research](prompts/03-keyword-research.md) | Generate primary, secondary, and long-tail keywords |
| 04 | [SEO Title Generator](prompts/04-seo-title-generator.md) | Create SEO-optimized blog titles |
| 05 | [Meta Generator](prompts/05-meta-generator.md) | Generate meta titles and descriptions |
| 06 | [Blog Outline Generator](prompts/06-blog-outline-generator.md) | Create H1-H3 structured outlines |
| 07 | [Long-form Blog Writer](prompts/07-long-form-blog-writer.md) | Write 1500-2500 word SEO blog posts |
| 08 | [FAQ Generator](prompts/08-faq-generator.md) | Generate FAQ sections with schema markup |
| 09 | [Content Cluster Generator](prompts/09-content-cluster-generator.md) | Design pillar-cluster architecture |
| 10 | [Internal Linking Generator](prompts/10-internal-linking-generator.md) | Recommend internal link structure |
| 11 | [Local SEO Optimizer](prompts/11-local-seo-optimizer.md) | Adapt content for local search |
| 12 | [CTA Generator](prompts/12-cta-generator.md) | Create contextual calls-to-action |
| 13 | [Final SEO Blog Pack](prompts/13-final-seo-blog-pack-generator.md) | Assemble complete publishable blog pack |

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📄 Example Output

We have included a complete, real-world case study for **Frost & Flour**, a custom homemade cake business based in Gadag, Karnataka (offering Birthday Cakes, Anniversary Cakes, Custom Cakes, Minimal Cakes, Bento Cakes, Wedding Cakes, and Fresh Homemade Cakes). 

Check out the [`outputs/`](outputs/) and [`examples/`](examples/) directories to see the results.

**Key Outputs Include:**
- Comprehensive Business Analysis
- Advanced Keyword Research & Mapping
- 2500+ Word High-Ranking SEO Blog Post
- FAQ Section with proper Schema Guidelines
- Mapped Content Cluster Architecture
- Local SEO Optimized Version
- The Complete Final SEO Blog Pack

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📚 Documentation

Detailed documentation and guides are available in the [`docs/`](docs/) directory.

| Document | Description |
|---|---|
| [SEO Fundamentals](docs/seo-fundamentals.md) | On-page, off-page, and technical SEO |
| [Prompt Engineering](docs/prompt-engineering.md) | Techniques and principles |
| [Search Intent](docs/search-intent.md) | Four types of search intent |
| [Keyword Intent Mapping](docs/keyword-intent-mapping.md) | Keywords to funnel stages |
| [Content Clusters](docs/content-clusters.md) | Pillar-cluster model |
| [Internal Linking](docs/internal-linking.md) | Link equity and strategy |
| [Local SEO](docs/local-seo.md) | Local search optimization |
| [Blog Structure](docs/blog-structure.md) | Optimal blog post anatomy |
| [Prompt Workflow](docs/prompt-workflow.md) | 13-step workflow guide |
| [Evaluation](docs/evaluation.md) | Quality metrics and scoring |
| [Best Practices](docs/best-practices.md) | Prompt engineering + SEO tips |
| [Limitations](docs/limitations.md) | Known limitations |
| [Future Improvements](docs/future-improvements.md) | Planned enhancements |

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🗺️ Roadmap

We are constantly evolving this framework. Please check our [ROADMAP.md](ROADMAP.md) for details on upcoming features, prompt optimizations, and planned integrations.

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🤝 Contributing

We welcome contributions from prompt engineers, SEO specialists, and developers! Read our [CONTRIBUTING.md](CONTRIBUTING.md) to learn how you can submit improvements, report bugs, or request new features.

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🙏 Acknowledgements

- The incredible open-source AI and prompt engineering communities.
- **Frost & Flour** for serving as the foundational case study.
- The global SEO community for continuously defining best practices in content strategy.

<p align="right"><a href="#top">⬆️ Back to Top</a></p>
