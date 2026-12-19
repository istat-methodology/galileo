# Use cases in official statistics

GALILEO is organized around statistical problems rather than specific AI models. Each use case provides a concrete setting in which methodological approaches can be compared under realistic quality, computational and governance constraints.

## UC01 — Economic activity coding (ATECO)

Assign economic activity codes to textual descriptions of enterprises and activities. Build on previously published work and investigate improvements in semantic retrieval, candidate ranking, classification, uncertainty estimation and human review.

Potential evaluation: recall@k, coding accuracy at relevant hierarchical levels, coverage and error rates.

## UC02 — Occupational coding (ISCO / CP)

Assign international or national occupational classification codes to job titles and descriptions. Investigate enriched classification descriptors, semantic retrieval, reranking and decision strategies, including uncertainty-aware coding.

Potential evaluation: recall@k, hierarchical coding accuracy, prediction-set coverage and size.

## UC03 — Financial statements analysis

Identify and extract evidence about enterprises' economic activities from financial statements, including XBRL explanatory notes. Initial research focuses on sentence-level classification into activity information, table content and absence of relevant information. Subsequent experiments may address structured information extraction and integration with economic activity coding.

Potential evaluation: macro-F1, per-class recall, calibration, extraction correctness and computational cost.

## UC04 — Territorial networks analysis

Support official statistical monitoring of territorial networks involved in preventing and responding to violence against women by extracting structured information from network agreements and protocols. Convert PDF documents to text, using OCR when necessary, and identify participating organizations and their categories, such as anti-violence centres, municipal police and hospitals.

A proposed validation protocol separates organization identification from category assignment, evaluates both against reviewed reference annotations, and examines prompt sensitivity, repeated-run variability and downstream error propagation. See [Quality and Validation](quality-and-validation.md).

Research challenges include document layout, heterogeneous terminology, entity boundaries, organization normalization, category assignment and evidence traceability. The scope is methodological and statistical: producing reliable structured information from documentary sources, not assessing political positions or inferring individual-level outcomes.

Potential evaluation: entity-level precision and recall, organization-category accuracy, document-level completeness and source-evidence correctness.

## UC05 — Text anonymisation and masking

Identify potentially identifying information in unstructured text and apply appropriate masking or replacement strategies. Investigate named entity recognition, rules, contextual classification and generative approaches, including hybrid pipelines. Distinguish detection from transformation and assess residual disclosure risk; masking alone does not establish anonymity.

Potential evaluation: sensitive-span recall and precision, residual disclosure risk, over-masking, preservation of analytical utility and processing cost.

## Connecting use cases and methodology

Use cases are intentionally independent of particular model families. Future experimental protocols will link each use case to applicable methodological building blocks, reference datasets, baselines, metrics and infrastructure configurations. A many-to-many mapping will support reuse of methods across statistical problems without assuming that results transfer automatically.

The evaluation measures above are candidates, not finalized acceptance criteria. No confidential source documents, personal data or restricted institutional material should be committed to this public repository.

## Cross-cutting synthetic datasets

All use cases may benefit from approved synthetic research artifacts, including fictional financial statements, controlled coding descriptions, fictional network protocols and synthetic sensitive spans. See [Synthetic Data Generation](synthetic-data.md).
