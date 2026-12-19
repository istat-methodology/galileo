# Hardware and Computational Infrastructure

## Hardware

Compare local Apple Silicon and authorized cloud GPU environments. Initial GPU candidates include NVIDIA T4, A10 and A100, subject to availability and budget. This is a proposed test matrix, not a measured ranking.

Record GPU, VRAM, CPU, RAM, storage, interconnect, runtime and precision. Separate cold and warm startup; measure time to first token, generation throughput, end-to-end dataset time, peak memory and cost per completed observation. Distinguish input processing from output generation and include batch size and concurrency.

Compare actual workload costs rather than hourly prices alone. Record cloud region, VM configuration, price date and idle overhead.

## Quantization

Compare higher-precision references with compatible lower-precision variants (e.g. 8-bit and 4-bit). Record exact format, algorithm, calibration data if used, engine and model revision. GGUF is a file format, not a quantization algorithm. Evaluate quality, memory and throughput under matched workloads. Reduced memory does not necessarily imply faster inference.

## Engines and harnesses

Separate model, inference engine, API server, interface and experimental harness. Candidate environments include llama.cpp, Ollama and LM Studio, with Open WebUI as an optional interface.

Use interactive chat for qualitative exploration and scripted harnesses for controlled benchmarks. Compare engines with identical model artifacts and settings where possible; otherwise document differences. Evaluate reproducibility, portability, API compatibility, operational complexity and performance.
