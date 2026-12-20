# Leaderboards and benchmarks

External benchmarks provide an evidence-based starting point for selecting models and agent harnesses for GALILEO experiments. This living catalog covers both open-weight and proprietary references, with an emphasis on task relevance, reproducibility and computational efficiency.

**Resource types**

- **Leaderboard:** published comparative results across models, configurations or systems.
- **Benchmark:** a defined evaluation dataset, protocol or suite, with or without a live ranking.
- **Catalog:** a collection of models or evaluation resources for discovering candidates.
- **Results dataset:** machine-readable evaluation results for independent analysis.

## 1. Text embeddings and semantic search

| Resource | Type | Scope and relevance to GALILEO |
| --- | --- | --- |
| [MTEB Leaderboard](https://leaderboard.mteb.org/) | Benchmark suite and leaderboard | Embedding evaluation across languages and tasks, including retrieval, classification, clustering and reranking. A primary reference for semantic search and automated ATECO/ISCO coding. |

## 2. Decision models, classification and NLI

| Resource | Type | Scope and relevance to GALILEO |
| --- | --- | --- |
| [Jev Decision Index](https://huggingface.co/spaces/multimodalart/jev-decision-index) · [Results dataset](https://huggingface.co/datasets/multimodalart/decision-index-leaderboard) | Leaderboard and results dataset | Dedicated decision-model evaluations, including classification, natural language inference and other decision tasks. The downloadable results support model shortlisting by size, configuration and task-specific performance. Public benchmark scores are available, but part of the composite index relies on private test sets. |
| [Artificial Analysis Decision Index](https://artificialanalysis.ai/evaluations/artificial-analysis-decision-index) · [Methodology](https://artificialanalysis.ai/methodology/decision-index) | Composite benchmark and leaderboard | Document screening and extraction, judgement, reasoning, tool selection and decision stability. Useful for comparing correctness, calibration, time and cost; some test sets are proprietary. |
| [DecisionBench](https://www.decisionbench.lol/) | Benchmark suite and leaderboard | Evaluates rule application, consistency, probabilistic decisions, fairness, reasoning and document processing. Useful for robustness testing beyond predictive accuracy. |
| [DecideBench](https://huggingface.co/spaces/choyiny/decidebench-leaderboard) · [Code and methodology](https://github.com/choyiny/decidebench) | Benchmark and comparative dashboard | Decision accuracy, latency and cost, including Pareto trade-offs and contrastive examples. Contains model-generated evaluation items; label quality and transfer to real statistical tasks require independent validation. |
| [SWE-Decide](https://swe-decide.dev/) | Benchmark and leaderboard | Software-engineering decisions; includes hosted and locally evaluated open-weight models. Relevant to research-agent routing, not a direct measure of statistical classification quality. Uses private evaluation tasks. |
| [Amplifying — Decision Models Index](https://amplifying.ai/decision-models) | Catalog | Discover decision models, APIs, open-weight alternatives, inference methods and research references. Not a single comparative ranking. |

For business accounts and automated coding, compare dedicated decision models with conventional classifiers, multilingual NLI models and general-purpose LLMs under a shared protocol. Measure class-level precision, recall and F1, probability quality (e.g. Brier score and calibration), robustness, abstention and latency where appropriate.

## 3. General-purpose and multilingual LLMs

| Resource | Type | Scope and relevance to GALILEO |
| --- | --- | --- |
| [Artificial Analysis](https://artificialanalysis.ai/models) | Comparative evaluation platform | General model capabilities, inference performance and API price. Includes open-weight and proprietary models; distinguish hosted performance from local inference. |
| [LiveBench](https://livebench.ai/) · [Evaluation repository](https://github.com/LiveBench/LiveBench) | Benchmark suite and leaderboard | Reasoning and practical agent-based tasks, including data analysis. Check the benchmark version: the current agent-based evaluation differs from the original question-answering suite; scored tasks are not all public. |
| [Open Multilingual LLM Evaluation Leaderboard](https://petruzetta-open-multilingual-llm-leaderboard.hf.space/?__theme=system) | Leaderboard | Cross-language evaluation, including Italian, on translated task datasets. Useful as a supplementary reference; translation artifacts and the currency of model coverage should be checked. |
| [Open ITA LLM Leaderboard](https://huggingface.co/spaces/mii-llm/open_ita_llm_leaderboard) | Leaderboard | Italian-language evaluation of open LLMs. Useful for language-specific discovery; check the date of the latest results and methodology before using it for shortlisting. |

Historical reference: the original Hugging Face [Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard/discussions/1135) was retired in March 2025 and should not be treated as an up-to-date ranking.

## 4. Information extraction and structured outputs

| Resource | Type | Scope and relevance to GALILEO |
| --- | --- | --- |
| [LLMStructBench](https://foundationmodels.bht-berlin.de/research-project/llmstructbench-structured-json-data-extraction-benchmark-and-evaluation/) | Research benchmark with comparative results | Evaluates extraction into JSON, including field correctness and output validity across prompting strategies. Relevant to extracting information from business accounts and territorial documents. Check availability of code and data before attempting replication. |
| [JSONSchemaBench](https://github.com/guidance-ai/jsonschemabench) | Benchmark | Tests structured-output engines using real-world JSON schemas, assessing constraint coverage, generation efficiency and output quality. Useful for comparing constrained decoding implementations; syntactic validity alone does not establish semantic extraction accuracy. |

## 5. Agent harnesses and tool calling

| Resource | Type | Scope and relevance to GALILEO |
| --- | --- | --- |
| [Harness Leaderboard](https://huggingface.co/spaces/harness-hub/harness-leaderboard) | Leaderboard | Compares coding-agent harnesses while controlling model weights and reasoning effort, with repeated attempts and uncertainty estimates. Relevant to harness selection, reliability, time and cost. |
| [Berkeley Function Calling Leaderboard (BFCL)](https://gorilla.cs.berkeley.edu/leaderboard.html) | Benchmark suite and leaderboard | Tests model-level function selection and tool invocation, including multi-turn scenarios. Complements harness-level evaluations rather than replacing them. |

## 6. Inference efficiency and local execution

| Resource | Type | Scope and relevance to GALILEO |
| --- | --- | --- |
| [Artificial Analysis](https://artificialanalysis.ai/) | Comparative evaluation platform | Independent model and API evaluation, including speed, latency and price. Useful for screening candidates and selecting baselines. |
| [SmolPerfLeaderboard](https://github.com/YuvrajSingh-mist/smolperfleaderboard) | Community benchmark and leaderboard project | Local execution of small open-weight models with engines such as llama.cpp and Ollama on consumer and edge hardware, including Apple Silicon. Treat as exploratory and verify hardware, power mode, quantization and measurement conditions. |

## 7. Benchmark discovery

| Resource | Type | Scope and relevance to GALILEO |
| --- | --- | --- |
| [Hugging Face — Leaderboards and benchmarks collection](https://huggingface.co/collections/clefourrier/leaderboards-and-benchmarks) | Catalog | Curated entry point for discovering additional evaluations across modalities and tasks. Some entries are historical; verify maintenance status individually. |

## Using leaderboards in research

- Consult task-specific and language-specific results rather than relying solely on overall rankings.
- Consider model size, licensing, governance constraints and available computational resources. Distinguish open weights from open-source software and openly available evaluation data.
- Record benchmark versions, access dates and the rationale for candidate selection. Preserve exact model revisions, prompts and evaluation configurations.
- Validate shortlisted models and harnesses on reproducible, use-case-specific experiments. Coding-agent rankings do not necessarily generalize to scientific research workflows.
- Assess benchmark transparency, test-set provenance, potential contamination, uncertainty and the availability of code and data. Private or synthetic test sets introduce different reproducibility and validity limitations.
- For efficiency comparisons, control hardware, inference engine, quantization, batch size, context length and concurrency. Keep hosted API measurements separate from local measurements.
- Avoid treating differences in aggregate rankings across incompatible protocols as direct evidence of model superiority. Consider accuracy, calibration, reliability, latency and resource usage jointly, as appropriate to the task.
- Keep this catalog current: review links and maintenance status periodically rather than copying model rankings that will quickly become outdated.

Leaderboards inform experimental design; they do not replace evaluation on our own datasets.

Last reviewed: 20 December 2026.
