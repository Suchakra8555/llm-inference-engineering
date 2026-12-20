# Learning Roadmap

Repository: https://github.com/Suchakra8555/llm-inference-engineering

Priority order: (1) C++ systems, (2) LLM fundamentals, (3) inference engine from scratch (flagship), (4) GPU and CUDA, (5) inference optimization, (6) benchmarking, (7) Asterisk and private telephony, (8) data engineering, (9) voice AI.

A milestone is marked complete only when there is implementation evidence in this repository. Current status of every item: Not Started.

## Flagship: Inference Engine Milestones (CPU first, GPU later)

### 1. Design the inference runtime architecture

- Status: Not Started
- Objective: Define modules, data flow and interfaces for a CPU-first inference runtime.
- Required concepts: Transformer inference pipeline; prefill vs decode; memory layout; C++ interface design.
- Implementation task: Write an architecture doc and module diagram.
- Expected output: docs/architecture/runtime-architecture.md plus a diagram.
- Testing approach: Walk one token through the diagram and confirm every stage has an owning module.
- GitHub evidence: none yet (planned location: docs/architecture/)
- Completion criteria: Doc and diagram committed; interfaces for tensor, ops, model, sampler and scheduler defined.

### 2. Implement basic tensor data structures in C++

- Status: Not Started
- Objective: Build a minimal tensor type.
- Required concepts: Shapes, strides, dtype, contiguous memory, ownership, RAII.
- Implementation task: Tensor class with owning storage and non-owning views.
- Expected output: Tensor library with unit tests.
- Testing approach: Unit tests for indexing, reshape, views and lifetime, run under AddressSanitizer.
- GitHub evidence: none yet (planned location: inference-engine/tensor-operations/)
- Completion criteria: Tests pass and ASan reports no leaks.

### 3. Implement tensor operations

- Status: Not Started
- Objective: Elementwise ops, reductions and softmax.
- Required concepts: Broadcasting; numerical stability.
- Implementation task: Implement add, mul, SiLU/GELU, softmax, reductions.
- Expected output: Op library.
- Testing approach: Compare against NumPy/PyTorch reference outputs on fixed inputs.
- GitHub evidence: none yet (planned location: inference-engine/tensor-operations/)
- Completion criteria: Outputs match the reference within a stated tolerance.

### 4. Implement matrix multiplication

- Status: Not Started
- Objective: Correct and progressively faster CPU matmul.
- Required concepts: Loop ordering, cache blocking, SIMD, threading.
- Implementation task: Naive, blocked, then multithreaded matmul.
- Expected output: Matmul variants plus measured GFLOPS per variant.
- Testing approach: Correctness against reference; benchmark each variant.
- GitHub evidence: none yet (planned location: inference-engine/matrix-multiplication/)
- Completion criteria: All variants correct; measurements recorded with hardware details.

### 5. Implement normalization

- Status: Not Started
- Objective: LayerNorm and RMSNorm.
- Required concepts: Mean/variance, epsilon, precision.
- Implementation task: Implement both norms.
- Expected output: Norm ops with tests.
- Testing approach: Match reference outputs on fixed inputs.
- GitHub evidence: none yet (planned location: inference-engine/tensor-operations/)
- Completion criteria: Outputs match reference within tolerance.

### 6. Implement attention

- Status: Not Started
- Objective: Causal multi-head attention with RoPE.
- Required concepts: Scaled dot-product attention, masking, multi-head split/merge, RoPE.
- Implementation task: Implement attention on top of tensor ops.
- Expected output: Attention module.
- Testing approach: Compare against a reference implementation on small fixed inputs.
- GitHub evidence: none yet (planned location: inference-engine/attention/)
- Completion criteria: Outputs match reference within tolerance.

### 7. Implement a Transformer block

- Status: Not Started
- Objective: Compose norm, attention, feed-forward and residuals.
- Required concepts: Pre-norm block layout, FFN variants, residual connections.
- Implementation task: Assemble a full block.
- Expected output: Transformer block module.
- Testing approach: Block output matches reference for one layer of a small model.
- GitHub evidence: none yet (planned location: inference-engine/transformer-block/)
- Completion criteria: Matches reference within tolerance.

### 8. Implement model weight loading

- Status: Not Started
- Objective: Load weights from a real checkpoint format.
- Required concepts: File formats (safetensors or GGUF), mmap, dtypes, tensor naming.
- Implementation task: Loader that maps checkpoint tensors into the runtime.
- Expected output: Weight loader.
- Testing approach: Load a small model; verify tensor shapes and checksums of selected tensors.
- GitHub evidence: none yet (planned location: inference-engine/ and llm-fundamentals/model-weights/)
- Completion criteria: A small real model loads with verified shapes.

### 9. Implement tokenization integration

- Status: Not Started
- Objective: Text in, token ids, text out.
- Required concepts: BPE tokenization, vocab and merges, special tokens.
- Implementation task: Integrate or implement a tokenizer.
- Expected output: Tokenizer module.
- Testing approach: Round-trip tests and comparison with a reference tokenizer on a sample set.
- GitHub evidence: none yet (planned location: inference-engine/token-generation/)
- Completion criteria: Token ids match the reference on the sample set.

### 10. Implement autoregressive token generation

- Status: Not Started
- Objective: End-to-end generation with sampling.
- Required concepts: Autoregressive loop, greedy, temperature, top-k, top-p.
- Implementation task: Generation loop and samplers.
- Expected output: CLI that generates text from a prompt.
- Testing approach: Greedy output matches the reference implementation on fixed prompts.
- GitHub evidence: none yet (planned location: inference-engine/token-generation/)
- Completion criteria: Greedy tokens match the reference.

### 11. Implement KV cache

- Status: Not Started
- Objective: Avoid recomputing keys and values.
- Required concepts: Prefill vs decode, cache layout, memory cost per token.
- Implementation task: Per-layer KV cache in the decode path.
- Expected output: KV cache module with measurements.
- Testing approach: Output identical with and without cache; measure speed-up.
- GitHub evidence: none yet (planned location: inference-engine/attention/ and llm-fundamentals/kv-cache/)
- Completion criteria: Identical output; speed-up measured and recorded.

### 12. Implement memory management

- Status: Not Started
- Objective: Control allocation in the hot path.
- Required concepts: Arena and pool allocators, alignment, lifetimes.
- Implementation task: Allocator for activations and cache.
- Expected output: Allocator plus peak-memory report.
- Testing approach: Measure peak memory; verify no per-token allocations in the hot path.
- GitHub evidence: none yet (planned location: inference-engine/memory-management/)
- Completion criteria: Allocation behaviour measured and documented.

### 13. Implement batching

- Status: Not Started
- Objective: Run multiple sequences per step.
- Required concepts: Padding vs ragged batches, batched matmul, attention masks.
- Implementation task: Batched forward pass.
- Expected output: Batching support with throughput measurements.
- Testing approach: Batched outputs equal single-sequence outputs; measure throughput vs batch size.
- GitHub evidence: none yet (planned location: inference-engine/batching/)
- Completion criteria: Correctness verified; results recorded.

### 14. Implement concurrent request handling

- Status: Not Started
- Objective: Serve multiple requests safely.
- Required concepts: Thread pools, queues, scheduling, synchronization.
- Implementation task: Request scheduler with worker threads.
- Expected output: Scheduler module.
- Testing approach: Concurrent client stress test; run ThreadSanitizer.
- GitHub evidence: none yet (planned location: inference-engine/serving/)
- Completion criteria: No data races under TSan; stress test passes.

### 15. Build a basic inference API

- Status: Not Started
- Objective: Expose generation over the network.
- Required concepts: HTTP, streaming responses, request lifecycle.
- Implementation task: Endpoint for generation with token streaming.
- Expected output: Running server plus client script.
- Testing approach: Integration test; measure TTFT and tokens/s under load.
- GitHub evidence: none yet (planned location: inference-engine/serving/)
- Completion criteria: Server works end to end; measurements recorded.

## Other Priorities

- P1 C++ Systems Programming: C++17/20, memory, RAII, smart pointers, move semantics, templates/STL, threads, mutexes, atomics, thread pools, async, sockets, profiling. Projects: thread pool, allocator, producer-consumer, task scheduler, memory profiling.
- P2 LLM Fundamentals: tokenization, embeddings, transformer, attention, RoPE, norms, FFN, weights, sampling, prefill/decode, KV cache. Goal: document the full inference pipeline and its compute and memory cost.
- P4 GPU and CUDA: GPU architecture, CUDA model, warps, memory hierarchy, coalescing, kernels, matmul and attention kernels, profiling. Goal: compare CPU vs GPU, measure transfer overhead.
- P5 Inference Optimization: FP32/FP16/BF16, INT8/INT4, weight-only quantization, KV cache optimization, paged attention, continuous and dynamic batching, speculative decoding, FlashAttention concepts, kernel fusion.
- P6 Benchmarking: TTFT, ITL, tokens/s, requests/s, GPU memory and utilization, cost per million tokens (only with reliable cost data). Compare own engine, llama.cpp, vLLM, SGLang, TensorRT-LLM where feasible.
- P7 Asterisk and Private Telephony: PBX, PJSIP, trunks, dial plans, RTP/SRTP, NAT, AI voice integration.
- P8 Data Engineering: validation, missing values, duplicates, normalization, large datasets, pipelines.
- P9 Voice AI: SIP/WebRTC, streaming STT/TTS, turn detection, interruption handling, end-to-end latency.
