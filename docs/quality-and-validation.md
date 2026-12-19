# Quality and Validation

New methods, unchanged quality requirements. AI outputs must be evaluated within the statistical process rather than treating model performance as sufficient evidence of fitness for production.

## Reference data

Define the target task, sampling strategy, annotation guidelines and reference standard. Where appropriate, use independent reviewers and adjudicate disagreements. Preserve independent evaluation data.

## Experimental variability

Compare alternative prompts and repeated runs under recorded model versions and inference settings. Distinguish prompt sensitivity from run-to-run variability. Report uncertainty and investigate errors rather than relying solely on aggregate scores.

## Stage-wise validation

For multi-stage pipelines, validate each stage and the end-to-end output. Territorial network analysis illustrates the distinction between identifying participating organizations and assigning organization categories. Establish task-specific quality gates and assess error propagation before downstream use.

## Task-specific evaluation

Use reference labels for classification, annotated entities and attributes for extraction, relevance judgments for retrieval, calibration for probabilistic decisions, and structured assessment criteria for free-form generation. Document acceptance criteria, limitations and human review requirements.

## Quality by design

Validation is part of experimental design, not an afterthought. Preserve traceability, reproducibility and comparability over time. These are proposed research principles, not institutional acceptance rules.

## Synthetic data quality

Assess utility and disclosure risk independently before transfer or release. Check label consistency, coverage, memorization and near duplicates; document provenance and applicable approvals. See [Synthetic Data Generation](synthetic-data.md).
