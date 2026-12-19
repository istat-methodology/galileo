# Fine-tuning and task adaptation

## Research question

When does task-specific adaptation improve quality enough to justify training and maintenance costs? Compare frozen models, prompting and adaptation on identical held-out data.

Fine-tuning updates pretrained model parameters using task-specific training examples. It is distinct from prompting, retrieval augmentation and training a separate classifier on frozen embeddings. The appropriate objective depends on the desired output, not simply on the size of the model.

## 1. Task taxonomy

| Task | Input | Output | Typical architecture | Training objective |
|---|---|---|---|---|
| Sentence embedding | Text | Dense vector | Encoder or embedding model | Contrastive or triplet loss |
| Text classification | Text | Distribution over classes | Encoder with classification head | Cross-entropy |
| Decision model | Text and optionally a question or hypothesis | Yes/no or decision distribution | Binary classifier, NLI encoder or generative model | Binary/multiclass cross-entropy or supervised generative loss |
| Information extraction | Text | Entities, spans or structured fields | Token classifier or generative model | Token-level cross-entropy or supervised generative loss |

### Sentence embeddings

The objective is to learn a representation in which semantically relevant texts are close. For automated coding, a positive pair might consist of an activity description and its correct classification descriptor; hard negatives are plausible but incorrect descriptors. Triplet loss encourages the anchor to be closer to the positive than the negative by a margin. Contrastive objectives can exploit multiple negatives in a batch. Evaluate retrieval recall@k and ranking quality on independent queries.

### Text classification

An encoder such as BERT, XLM-R or DeBERTa maps text to a representation; a classification head maps it to logits. Softmax produces a distribution over mutually exclusive labels. Cross-entropy penalizes low probability assigned to the reference label. A frozen encoder plus a lightweight classifier is a useful baseline before adapting the encoder. Raw softmax scores are not necessarily calibrated probabilities.

### Decision models

A decision model is defined by its task and output rather than by a unique architecture. For example: Does this sentence contain information about the economic activity of an enterprise?

Three alternatives deserve comparison:

- Binary classification: directly learn the yes/no decision from labeled examples.
- Natural language inference (NLI): pair the text (premise) with a hypothesis, such as "The text describes the economic activity of the enterprise", and estimate entailment, contradiction or neutrality. Map these outcomes to the operational decision explicitly.
- Generative fine-tuning: train a decoder model to return an allowed label or structured decision. Constrained decoding can enforce valid outputs but does not guarantee correctness or calibration.

NLI is especially interesting when decisions are expressed as natural-language hypotheses. A task-specific classifier may be more efficient when the decision is fixed.

### Information extraction

Token classification and named entity recognition (NER) are suitable when the desired information corresponds to identifiable spans. Supervised instruction fine-tuning (SFT) of a generative model can support more complex structured outputs, such as JSON records. Evaluate both schema validity and factual grounding; a valid JSON record can still contain unsupported information.

## 2. Adaptation strategies

| Strategy | What is trained | Main trade-off |
|---|---|---|
| Frozen encoder + classifier | Classification head only | Low training cost; limited adaptation |
| Full fine-tuning | All model parameters | Greater flexibility; higher memory and compute |
| LoRA | Low-rank adapter parameters | Parameter-efficient adaptation |
| QLoRA | Adapters over a frozen quantized base model | Reduced base-weight memory; hardware and runtime constraints |

LoRA approximates a weight update using low-rank trainable matrices while keeping the original weights frozen. QLoRA combines this idea with a quantized frozen base model. SFT describes the supervised training objective, whereas LoRA and QLoRA describe how parameters are adapted; they are not mutually exclusive alternatives.

Record trainable parameters, optimizer, learning rate, seeds, epochs, precision, training time and memory.

## 3. Proposed initial experiment: financial statements

Classify sentences into three mutually exclusive labels: economic activity information, table content, and absence of relevant information. Develop annotation guidelines, define precedence for ambiguous cases and adjudicate disagreements. Keep confidential data in authorized environments.

The following E0–E6 ladder operationalizes the progression from conventional methods to adapted LLMs. Exact model choices and intermediate configurations remain subject to experimental design.

| ID | Configuration | Purpose |
|---|---|---|
| E0 | TF-IDF + logistic regression | Conventional baseline |
| E1 | Frozen sentence embeddings + logistic regression | Value of pretrained representations |
| E2 | Frozen transformer encoder + classification head | Task-specific head |
| E3 | Fine-tuned encoder + classification head | Value of encoder adaptation |
| E4 | Zero-shot or few-shot NLI | Hypothesis-based decision baseline |
| E5 | Prompted generative LLM with constrained labels | Generative baseline without training |
| E6 | Generative LLM with SFT + LoRA or QLoRA | Value of parameter-efficient adaptation |

Use the same held-out observations for all experiments. Split by enterprise or document before generating training examples to prevent leakage. Synthetic examples may augment training after validation, but the primary test set should reflect real task conditions and remain independent. Do not publish sensitive text.

## 4. Evaluation and reporting

Report accuracy, macro-F1, per-class precision and recall, confusion matrices, calibration (Brier score, log loss and reliability curves where appropriate), and coverage versus error for abstaining systems. Measure training time, inference latency, throughput, peak RAM/VRAM and cost per completed observation. Compare paired predictions and quantify uncertainty where feasible.

The goal is not to identify the largest or most sophisticated model, but the least resource-intensive configuration meeting predeclared statistical quality requirements.

This document is a research protocol under development, not a report of completed experiments.

## Synthetic training data

Compare real-only, synthetic-only and mixed training sets, controlling for training size and compute where possible. Generate from development data only and evaluate on an independent real test set. See [Synthetic Data Generation](synthetic-data.md).
