<a name="top"></a>

![AI SEO Blog & Content Cluster Generator](assets/banner.svg)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)

> A professional prompt engineering toolkit that generates complete SEO-optimized blog packs for businesses using Large Language Models. Model-agnostic. Production-ready. Frost & Flour case study included.

---

## Table of Contents
1. [Features](#✨-features)
2. [System Architecture](#🏗️-system-architecture)
3. [Prompt Execution Flow](#🔄-prompt-execution-flow)
4. [Prompt Engineering](#🧠-prompt-engineering)
5. [SEO Strategy](#📊-seo-strategy)
6. [Search Intent & Keywords](#🔍-search-intent--keywords)
7. [Local SEO](#📍-local-seo)
8. [Repository Structure](#📁-repository-structure)
9. [Quick Start](#🚀-quick-start)
10. [Prompt Library](#📋-prompt-library)
11. [Example Outputs](#📄-example-outputs)
12. [Documentation](#📚-documentation)
13. [Visual Documentation](#📐-visual-documentation)
14. [Supported Models](#🤖-supported-models)
15. [Roadmap](#🗺️-roadmap)
16. [Contributing](#🤝-contributing)
17. [License](#📜-license)
18. [Acknowledgements](#🙏-acknowledgements)

---

## ✨ Features
- 🚀 **End-to-End Pipeline**: Complete flow from business analysis to fully written SEO blogs.
- 🧱 **Content Clusters**: Automatically generate pillar pages and cluster topics.
- 🎯 **Intent-Driven**: Focus on Informational, Navigational, Commercial, and Transactional intents.
- 📍 **Local SEO**: Specialized prompts for dominating local search rankings.
- ⛓️ **Modular Prompt Chaining**: Connect outputs of one prompt as inputs to the next.
- 📝 **Structured Outputs**: Consistent markdown and JSON output formats.
- 🤖 **Model Agnostic**: Works with GPT-4, Claude 3, Gemini Pro, and Llama 3.
- 🎓 **Comprehensive Docs**: Extensive documentation on SEO best practices.
- 📊 **Detailed Examples**: Includes a complete case study for a fictional bakery ("Frost & Flour").
- ⚡ **Production-Ready**: Prompts designed for reliability and minimal hallucination.

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🏗️ System Architecture  

The pipeline consists of 13 modular steps grouped into distinct phases: Analysis, Strategy, Content, and Finalization.

```mermaid
graph TD
    A[Business Analysis] --> B(Strategy Phase)
    B --> C(Content Generation Phase)
    C --> D(Finalization Phase)
```

![Workflow Overview](assets/seo-workflow.svg)

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🔄 Prompt Execution Flow

This sequence shows how the User interacts with the System and AI Models to produce a complete SEO pack.

```mermaid
sequenceDiagram
    User->>System: Provide Business Info
    System->>Model: 01-business-analyzer
    Model-->>System: Business Context
    System->>Model: 03-keyword-research
    Model-->>System: Keyword Strategy
```

![Prompt Pipeline](assets/blog-generation.svg)

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🧠 Prompt Engineering

Our toolkit uses modular prompt chaining. Complex tasks are broken down into smaller, focused prompts to improve output quality and consistency.

![Prompt Chaining](assets/evaluation-pipeline.svg)

```mermaid
flowchart LR
    P1(Prompt 1) -- Output 1 --> P2(Prompt 2)
    P2 -- Output 2 --> P3(Prompt 3)
```

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📊 SEO Strategy

The toolkit builds content clusters around pillar topics, aligning with target keyword intents and optimizing for local SEO when applicable.

![Content Cluster](assets/content-cluster.svg)

```mermaid
mindmap
  root((Pillar Content))
    Cluster 1
      Subtopic A
      Subtopic B
    Cluster 2
      Subtopic C
      Subtopic D
```

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🔍 Search Intent & Keywords

We target four primary intent types:
1. **Informational**: Searching for knowledge.
2. **Navigational**: Looking for a specific site.
3. **Commercial**: Investigating products/services.
4. **Transactional**: Ready to buy.

![Search Intent](assets/search-intent.svg)

```mermaid
graph LR
    I(Intent) --> Informational
    I --> Navigational
    I --> Commercial
    I --> Transactional
```

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📍 Local SEO

Local SEO helps businesses like our example "Frost & Flour" capture nearby customers searching for local services and products.

![Local SEO](assets/keyword-flow.svg)

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📁 Repository Structure

```text
.
├── .editorconfig
├── .gitattributes
├── .github
│   ├── FUNDING.yml
│   ├── ISSUE_TEMPLATE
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
├── assets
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
├── diagrams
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
├── docs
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
├── examples
│   ├── custom-business-template.md
│   ├── frost-and-flour-walkthrough.md
│   └── quick-start.md
├── outputs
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
└── prompts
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

![Repository Architecture](assets/repository-architecture.svg)

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🚀 Quick Start
1. **Clone the repository**: `git clone https://github.com/Omkar2005494/FUTURE_PE_03`
2. **Review documentation**: Start with `docs/seo-fundamentals.md`.
3. **Analyze Business**: Run prompt `01-business-analyzer.md`.
4. **Generate Strategy**: Execute keyword and cluster prompts.
5. **Create Content**: Chain outputs into the blog writer prompt.

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📋 Prompt Library

| # | Name | Purpose | File |
|---|---|---|---|
| 01 | Business Analyzer | Analyze business details | [Link](prompts/01-business-analyzer.md) |
| 02 | Keyword Intent Mapper | Map keyword intent | [Link](prompts/02-keyword-intent-mapper.md) |
| 03 | Keyword Research | Find related keywords | [Link](prompts/03-keyword-research.md) |
| 04 | SEO Title Generator | Generate optimized titles | [Link](prompts/04-seo-title-generator.md) |
| 05 | Meta Generator | Generate meta tags | [Link](prompts/05-meta-generator.md) |
| 06 | Blog Outline Generator | Create structured outlines | [Link](prompts/06-blog-outline-generator.md) |
| 07 | Long Form Blog Writer | Write complete articles | [Link](prompts/07-long-form-blog-writer.md) |
| 08 | FAQ Generator | Generate schema-ready FAQs | [Link](prompts/08-faq-generator.md) |
| 09 | Content Cluster Generator| Design content clusters | [Link](prompts/09-content-cluster-generator.md) |
| 10 | Internal Linking Generator| Plan internal links | [Link](prompts/10-internal-linking-generator.md) |
| 11 | Local SEO Optimizer | Optimize for local search | [Link](prompts/11-local-seo-optimizer.md) |
| 12 | CTA Generator | Create compelling CTAs | [Link](prompts/12-cta-generator.md) |
| 13 | Final SEO Blog Pack | Combine everything | [Link](prompts/13-final-seo-blog-pack-generator.md) |

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📄 Example Outputs

Explore the "Frost & Flour" case study, featuring a comprehensive 2600+ word blog post output.

| Step | Output | Description |
|---|---|---|
| 01 | [Business Analysis](outputs/01-business-analysis.md) | Bakery overview |
| 02 | [Keyword Research](outputs/02-keyword-research.md) | Target keywords |
| 03 | [SEO Outline](outputs/03-seo-outline.md) | Structured post outline |
| 04 | [Meta Tags](outputs/04-meta-tags.md) | Optimized tags |
| 05 | [Full Blog Post](outputs/05-full-blog-post.md) | The 2600+ word article |
| 06 | [FAQ Section](outputs/06-faq-section.md) | Common questions |
| 07 | [Internal Links](outputs/07-internal-links.md) | Linking strategy |
| 08 | [Content Cluster](outputs/08-content-cluster.md) | Pillar and cluster ideas |
| 09 | [Local SEO](outputs/09-local-seo-version.md) | Locally targeted version |
| 10 | [Complete Pack](outputs/10-complete-seo-blog-pack.md) | Final package |

![Blog Generation](assets/blog-generation.svg)

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📚 Documentation

| Document | Description |
|---|---|
| [Best Practices](docs/best-practices.md) | SEO best practices |
| [Blog Structure](docs/blog-structure.md) | Ideal article formatting |
| [Content Clusters](docs/content-clusters.md) | Pillar & cluster theory |
| [Evaluation](docs/evaluation.md) | Assessing quality |
| [Future Improvements](docs/future-improvements.md) | Upcoming features |
| [Internal Linking](docs/internal-linking.md) | Link architecture |
| [Keyword Intent](docs/keyword-intent-mapping.md) | Understanding intent |
| [Limitations](docs/limitations.md) | Known constraints |
| [Local SEO](docs/local-seo.md) | Local optimization |
| [Prompt Engineering](docs/prompt-engineering.md) | Prompting strategies |
| [Prompt Workflow](docs/prompt-workflow.md) | Step-by-step pipeline |
| [Search Intent](docs/search-intent.md) | Intent fundamentals |
| [SEO Fundamentals](docs/seo-fundamentals.md) | Basic SEO concepts |

```mermaid
graph TD
    D[Documentation] --> S(Strategy)
    D --> E(Execution)
    D --> T(Theory)
```

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 📐 Visual Documentation

### SVG Assets
| Asset | Description |
|---|---|
| banner.svg | Main repository banner |
| blog-generation.svg | Blog creation pipeline |
| content-cluster.svg | Pillar cluster layout |
| evaluation-pipeline.svg | Prompt evaluation flow |
| keyword-flow.svg | Keyword mapping strategy |
| logo.svg | Project logo |
| repository-architecture.svg| Folder structure diagram |
| roadmap.svg | Project roadmap visualization |
| search-intent.svg | Intent mapping types |
| seo-workflow.svg | End-to-end SEO process |

### Mermaid Diagrams
| Type | Files |
|---|---|
| Flowcharts | seo-generation-pipeline.md, search-intent-flow.md |
| Sequences | prompt-workflow.md |
| Mind Maps | content-cluster-architecture.md |
| Architectures | repository-architecture.md |

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🤖 Supported Models

Compatible with major LLMs (GPT-4, Claude 3, Llama 3, Gemini Pro). View full details in [SUPPORTED_MODELS.md](SUPPORTED_MODELS.md).

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🗺️ Roadmap

```mermaid
timeline
    title Project Timeline
    Q1 2024 : Initial Release : Basic Prompts
    Q2 2024 : Local SEO Update : Cluster Support
    Q3 2024 : API Integration : Automation
```

![Roadmap](assets/roadmap.svg)

<p align="right"><a href="#top">⬆️ Back to Top</a></p>

---

## 🤝 Contributing
Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## 📜 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgements
Built by Omkar2005494. Thanks to the open-source SEO and Prompt Engineering communities.
