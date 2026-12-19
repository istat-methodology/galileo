# Research methodology

## From tool exploration to scientific experiments

Exploratory runs establish feasibility; controlled experiments test explicit hypotheses. Define the task, population, unit of analysis, reference labels, sampling strategy, baseline and acceptance criteria before comparing configurations.

## Experimental design

Freeze held-out test data. Separate training, validation and test observations by relevant entity or source to avoid leakage. Document annotation and adjudication. Compare models on identical observations, report paired differences and uncertainty intervals where appropriate, and repeat stochastic experiments.

## Evaluation

For classification report accuracy, macro-F1, per-class precision and recall, confusion matrices and abstention coverage. For retrieval report recall@k and MRR. For extraction evaluate field-level correctness and unsupported outputs. For probabilistic decisions evaluate calibration, Brier score and log loss. Consider conformal prediction when assumptions and validation support it.

Measure end-to-end runtime, time to first token, throughput, peak RAM/VRAM, failure rate and cost per 1,000 observations. Record model revision, engine version, hardware, batch size, context length, concurrency, prompts and decoding settings.

## Decision rule

Identify Pareto-efficient configurations and select the least resource-intensive configuration meeting predeclared quality and operational constraints. Treat frontier models as reference points, not ground truth.

Version code, dataset manifests, configurations and results. Report negative results and distinguish measurements from estimates. Keep confidential data outside this public repository.

## Quality and validation

Exploring a tool is distinct from designing a scientific experiment. Specify reference data, repeated runs, evaluation criteria and quality gates before interpreting results. See [Quality and Validation](quality-and-validation.md).

## Synthetic datasets and experimental workflow

Separate protected reference data from portable research artifacts. Split real data before generation, validate synthetic utility and disclosure risk, obtain applicable approval for transfer, and retain an independent real test set for final evaluation. See [Synthetic Data Generation](synthetic-data.md).
