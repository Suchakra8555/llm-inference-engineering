# Benchmarking Methodology

## Record for every run

Model architecture and parameter count; GPU/CPU model; quantization format; input and output token counts; concurrent requests; software versions and commit hash.

## Metrics

Time to First Token (TTFT); Inter-Token Latency (ITL); tokens per second; requests per second; GPU memory usage; GPU utilization; cost per million tokens only where reliable cost data exists.

## Rules

- Only measured results are recorded. Never estimate or copy numbers from elsewhere into results.
- Warm up before measuring; repeat runs; report median and p95/p99.
- Same prompts, same token counts and same hardware across systems being compared.
- Keep raw outputs and scripts next to the results.

## Comparison targets

Own implementation; llama.cpp; vLLM; SGLang; TensorRT-LLM where feasible.
