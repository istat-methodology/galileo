# Fine-tuning and task adaptation

## Research question

When does task-specific adaptation improve quality enough to justify training and maintenance costs? Compare frozen models, prompting and adaptation on identical held-out data.

## Task families

- Embeddings: contrastive or ranking objectives for retrieval, using positive and hard-negative pairs.
- Classification and decision models: train a classifier head or adapt an encoder/decoder; evaluate calibrated probabilities and abstention.
- Information extraction: supervised instruction tuning with structured target outputs; validate schema and factual correctness.

## Adaptation strategies

Compare frozen representations plus a lightweight classifier, full fine-tuning where feasible, LoRA and QLoRA. Record trainable parameters, optimizer, learning rate, seeds, epochs, precision, training time and memory.

## Proposed initial experiment

Sentence-level classification of economic activity evidence in financial statements, using three labels: activity information, table content, and absence of relevant information. Develop annotation guidelines and adjudicated examples. Keep confidential data in authorized environments.

Synthetic examples may augment training after validation, but the primary test set should reflect real task conditions and remain independent. Report baseline comparisons, per-class performance, calibration and resource costs. Do not publish sensitive text.
