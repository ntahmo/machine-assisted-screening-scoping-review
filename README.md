# Human-in-the-loop machine learning with community engagement reduces title, abstract, and full-text screening workload in knowledge synthesis

**Applied Machine Learning | Natural Language Processing | Evidence Synthesis**

[Journal of Clinical Epidemiology (2026)](https://doi.org/10.1016/j.jclinepi.2026.112541)

### Overview

This project integrates human judgment, community engagement, and machine learning to reduce manual screening workload in evidence synthesis.

The workflow was developed and evaluated within a scoping review of knowledge user participation in infectious disease transmission modeling.

### Key results

| Screening stage | Modeling approach | Workload reduction |
| :--- | :--- | ---: |
| Title and abstract | Random Forest | 48.3% |
| Full-text | Contextual ridge logistic regression | 81.3% |

### Methods and tools

| Domain | Methods |
| :--- | :--- |
| Machine learning | Random Forest, regularized logistic regression |
| Natural language processing | Tokenization, n-grams, TF-IDF, contextual feature engineering |
| Document processing | PDF text extraction, OCR, fuzzy matching, text caching |
| Model evaluation | Repeated cross-validation, held-out testing, classification metrics, bootstrap confidence intervals |
| Programming | R |

### Repository structure

| Directory | Description |
| :--- | :--- |
| [`scripts/`](scripts/) | Text preprocessing, rule-based screening, machine learning, and model evaluation |
| [`title&abstract_citations/`](title%26abstract_citations/) | Citation datasets for title and abstract screening |
| [`fulltext_citations/`](fulltext_citations/) | Citation datasets for full-text screening |
| [`outputs/`](outputs/) | Research figures and model evaluation outputs |

### Reproducibility

The repository contains the analytical scripts used in the published study. Required R packages are specified within each script.

Full-text screening requires authorized access to the relevant PDF documents and a citation-to-PDF index. Local file paths and external API configurations must be adapted to the user's computational environment.

The workflow can be adapted to other evidence synthesis projects, subject to context-specific model development and validation.

### Publication

Human-in-the-loop machine learning with community engagement reduces title, abstract, and full-text screening workload in knowledge synthesis.

*Journal of Clinical Epidemiology* (2026).

DOI: [10.1016/j.jclinepi.2026.112541](https://doi.org/10.1016/j.jclinepi.2026.112541)

### License

The analytical code is distributed under the [MIT License](LICENSE). Third-party bibliographic content remains subject to applicable copyright and licensing conditions.
