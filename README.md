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
| [`screening_audit/`](screening_audit/) | Consolidated citations, triage, predictions and count reconciliation |
| [`outputs/`](outputs/) | Research figures and model evaluation outputs |

### Screening data and availability

The repository includes citation-level datasets containing study titles,
identifiers, screening decisions and model predictions. Abstracts,
full-text articles and reviewer notes are not included in the current
public datasets.

The [screening audit](screening_audit/README.md) provides detailed
documentation of the original screening workflow, subsequent screening
rounds, duplicate resolution and reconciliation with the published
manuscript, including remaining discrepancies.

### Reproducibility

Run the scripts from the repository root. Each script lists the R packages it requires. For translation during title and abstract screening, set the `DEEPL_KEY` environment variable to your DeepL API key.

The public tables support auditing. To run the modeling scripts, obtain authorized, complete original citation exports and place them under the Git-ignored `local_inputs/` directory. Preserve the original headers, identifiers and contents. The Random Forest script needs abstract text. Full-text regression uses original metadata including authors, DOIs and the exclusion reasons in `Notes`.

```text
local_inputs/
├── title&abstract_citations/
│   ├── manually_included.csv
│   ├── manually_excluded.csv
│   └── unlabeled_set.csv
└── fulltext_citations/
    ├── manually_included.csv
    ├── manually_excluded.csv
    └── unscreened_set.csv
```

The regression script reads `fulltext_citations/prefound_papers.csv` directly. The December tables document a separate follow-up and should not be appended to the original training exports. Keep generated citation exports private because they can carry through original text and metadata.

Full-text screening requires authorized access to the articles. Place the PDFs in `fulltext_pdfs/` at the repository root.

For full-text regression, copy [`citation_pdf_index_template.csv`](citation_pdf_index_template.csv) to `citation_pdf_index.csv` in the repository root. Replace the fictional examples with one row per PDF. In `File_clean`, enter the exact filename in the format `Authors - YYYY - Title.pdf`. The script matches citations by title and creates `cached_texts/` locally to store extracted text.

The workflow can be adapted to other evidence synthesis projects, subject to context-specific model development and validation.

### Fitted model artifacts

The fitted models and preprocessing components are provided to support future application of the machine learning screening workflow.

| File                         | Description                                                                                                           |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `rf_fit_model.rds`           | Fitted Random Forest model for title and abstract screening                                                           |
| `reglr_glmnet_model.rds`     | Fitted ridge logistic regression model for full-text screening                                                        |
| `fulltext_preprocessing.rds` | Training vocabulary, fitted TF-IDF transformer, feature names, regularization parameter, and classification threshold |

The full-text preprocessing components preserve the fitted text representation and expected model feature structure. Tokenization and contextual feature engineering are implemented in the analytical scripts.

The fitted objects can be loaded in R using:

```r
rf_fit <- readRDS("rf_fit_model.rds")
final_glmnet <- readRDS("reglr_glmnet_model.rds")
preprocessing <- readRDS("fulltext_preprocessing.rds")
```

Application to new documents requires consistent preprocessing, feature construction, and feature ordering. Performance should be evaluated within the intended application context.

### Publication

Human-in-the-loop machine learning with community engagement reduces title, abstract, and full-text screening workload in knowledge synthesis.

*Journal of Clinical Epidemiology* (2026).

DOI: [10.1016/j.jclinepi.2026.112541](https://doi.org/10.1016/j.jclinepi.2026.112541)

### License

The analytical code is distributed under the [MIT License](LICENSE). Third-party bibliographic content remains subject to applicable copyright and licensing conditions.
