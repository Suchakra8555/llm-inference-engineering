# LLM Inference Engineering

Hands-on journey into LLM inference engineering, C++ systems programming, GPU computing, CUDA, inference optimization, benchmarking, and enterprise voice AI infrastructure.

Repository: https://github.com/Suchakra8555/llm-inference-engineering

> Status: early stage. This is a hands-on engineering project, not a collection of tutorials. Nothing is listed as implemented until the code, tests and measurements are in this repository.

## 1. Project overview

The flagship project is an LLM inference engine written from scratch in C++, starting on CPU and then adding CUDA acceleration. Supporting tracks cover LLM internals, inference optimization, benchmarking, Asterisk private telephony, data engineering and voice AI systems.

## 2. Why I am building this

I want to understand inference systems at a low level: how a token moves through a transformer, where time and memory go, and how serving systems such as llama.cpp and vLLM make it fast. The goal is the ability to implement and optimize an inference runtime, and to apply it to real-time voice AI infrastructure.

## 3. Main engineering objectives

- Build a CPU inference runtime in C++ that loads real model weights and generates text.
- Add KV cache, memory management, batching, concurrent request handling and a basic API.
- Learn CUDA and move the hot paths to GPU, with profiling.
- Study and measure optimizations: quantization, continuous batching, speculative decoding, kernel fusion.
- Benchmark honestly against llama.cpp, vLLM, SGLang and, where feasible, TensorRT-LLM.
- Connect the runtime to a voice pipeline (SIP, streaming STT/TTS) and measure end-to-end latency.

## 4. Technology stack

C++17/20, CMake, CUDA, Python (tooling, reference checks, data work), Asterisk/PJSIP, sanitizers (ASan, TSan), profilers (perf, Nsight where available).

## 5. Learning roadmap

See roadmap/learning-roadmap.md. Priority order: C++ systems, LLM fundamentals, inference engine from scratch, GPU/CUDA, inference optimization, benchmarking, Asterisk, data engineering, voice AI.

## 6. Repository structure

```text
llm-inference-engineering/
  README.md
  roadmap/                 learning roadmap and progress log
  cpp-systems/             fundamentals, memory-management, concurrency, networking
  llm-fundamentals/        transformer-architecture, attention, tokenization, kv-cache, model-weights
  inference-engine/        tensor-operations, matrix-multiplication, attention, transformer-block,
                           token-generation, memory-management, batching, serving
  gpu-cuda/                cuda-fundamentals, cuda-kernels, gpu-memory, optimization, profiling
  inference-optimization/  quantization, kv-cache-optimization, continuous-batching,
                           speculative-decoding, kernel-fusion
  benchmarking/            methodology, experiments, results, comparisons
  asterisk-private-telephony/  fundamentals, pjsip, sip-routing, integrations
  data-engineering/        data-cleaning, preprocessing, pipelines
  voice-ai/                architecture, streaming, latency-optimization, integrations
  docs/                    architecture, experiments, technical-notes, diagrams, templates
```

## 7. Progress tracking

- roadmap/progress.md is the evidence log: each entry links to a commit and, where measured, results.
- A Notion dashboard mirrors the roadmap for non-code readers.
- Milestones are marked complete only with implementation evidence here.

Current progress: no milestones completed yet.

## 8. Benchmarking methodology

Details in benchmarking/methodology/. Summary: record hardware, software versions, model, quantization, input/output token counts and concurrency for every run. Warm up, repeat, and report medians and p95/p99. Track TTFT, inter-token latency, tokens/s, requests/s, GPU memory and utilization. Only measured results are recorded; results without hardware and configuration are not accepted.

## 9. References and resources

- Attention Is All You Need (Vaswani et al., 2017)
- llama.cpp: https://github.com/ggml-org/llama.cpp
- vLLM: https://github.com/vllm-project/vllm
- SGLang: https://github.com/sgl-project/sglang
- TensorRT-LLM: https://github.com/NVIDIA/TensorRT-LLM
- FlashAttention (Dao et al.)
- Efficient Memory Management for LLM Serving with PagedAttention (Kwon et al.)
- NVIDIA CUDA C++ Programming Guide
- Asterisk documentation: https://docs.asterisk.org

## Safety notes

No secrets, API keys, credentials or proprietary employer code belong in this repository.
