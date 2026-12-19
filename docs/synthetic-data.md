# Synthetic Data Generation

Synthetic datasets are a cross-cutting research area for GALILEO: they support task adaptation, controlled benchmarking, portability and research under data-access constraints. Synthetic does not automatically mean anonymous or approved for transfer.

## Workflow

1. Sample and annotate real data in an authorized protected environment.
2. Split by source document or enterprise before generation; reserve an independent real test set.
3. Generate synthetic development data using approved inputs and environments.
4. Evaluate label consistency, diversity, representativeness, duplicates, memorization and disclosure risk.
5. Obtain applicable approval before transferring or publishing artifacts.
6. Benchmark and adapt models using approved datasets; validate final performance on independent real data in the protected environment.

## Methods to investigate

- Rule-based and template generation.
- LLM-based generation conditioned on labels and attributes.
- Paraphrasing and controlled linguistic variation.
- Counterfactual examples and hard negatives.
- Teacher-generated labels and teacher-student distillation (a downstream training strategy).
- Differentially private generation where applicable, with explicit privacy assumptions and accounting.

## Evaluation

Assess utility and privacy separately. Measure label correctness, diversity, class balance, semantic coverage, near-duplicate rates, subgroup performance, downstream accuracy and disclosure risk. Record generator versions, prompts, sampling parameters, provenance, review procedures and limitations. Avoid using held-out examples to guide generation or tune models.

## Initial financial statements experiment

Compare real-only, synthetic-only and mixed training sets, with illustrative synthetic increments of 1,000, 5,000 and 10,000 examples. Use a fixed independent real test set and comparable training settings; include matched-size controls to separate data quantity from source effects. Report macro-F1, per-class recall, calibration and resource costs. These configurations are proposals, not completed experiments.

## Other use cases

Economic activity and occupational coding: controlled descriptions, hard negatives and rare classes. Territorial networks: fictional protocols and organization categories. Anonymisation: fictional identifiers and contextual sensitive spans. Synthetic artifacts require task-specific quality and disclosure review before release.
