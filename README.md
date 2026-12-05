# Hi, I'm [Beans](https://github.com/Cyrax321)

[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-Cyrax321%20(16%20Models)-yellow)](https://huggingface.co/Cyrax321)
[![Portfolio](https://img.shields.io/badge/Portfolio-anandhupshaji.me-blue)](https://anandhupshaji.me)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-anandhupshaji-0A66C2)](https://linkedin.com/in/anandhupshaji)

I am an ML systems engineer, TensorFlow core contributor, and founder building an independent AI lab dedicated to **Sovereign Machine Intelligence.**

I believe every individual deserves uncompromising privacy without diluting themselves into centralized systems, and every organization must own sovereign AI: models, data, and agent runtimes they govern locally, without leaking proprietary state to cloud monopolies.

Centralized AI stacks are fundamentally brittle and insecure. Real-world autonomy requires two co-designed layers:
- **Agents and Harnesses That Do Not Break**: Deterministic execution harnesses and runtimes with cryptographic event hashing, immutable action ledgers, and semantic checkpoints that guarantee zero side-effect duplication and verifiable recovery across multi-hour executions.
- **Task-Specific Sovereign Models**: Lean, domain-specialized architectures engineered specifically for the job, running privately offline or on-premises with zero external data egress.

Building the engineering stack for production sovereign autonomy.

---

## Research and Engineering Categories

### 1. Sovereign Agent Runtimes, Harnesses, and Reliability Infrastructure (Flagship Work)

Building autonomous agent execution harnesses and runtimes that do not break, crash, or duplicate destructive side-effects during long-horizon workflows.

#### <span style="color:#22c55e">Currently shipping realtime open source</span> <img src="assets/blinking-dot.gif" width="10" height="10" alt="live" style="vertical-align:middle">

- **[CONTINUUM](https://github.com/Cyrax321/CONTINUUM)** · [[Live Demo](https://continuum-nu-six.vercel.app)] · [[PyPI](https://pypi.org/project/continuum-agent/)] · [[Docker GHCR](https://github.com/Cyrax321/CONTINUUM/pkgs/container/continuum)]  
  *Production-grade infrastructure for verifiable semantic recovery of long-running autonomous AI agents.*  
  **Apache 2.0 · Python 3.11+ · 28★ · 55 forks · 58 contributors · 4,230+ tests · 14 Phase 6 recovery scenarios**
  
  Solves the multi-hour agent crash failure mode: replaces naive context replay and token-burning hallucinated recoveries with deterministic, verifiable resumption.
  - **Zero Side-Effect Duplication**: Cryptographically tamper-evident SHA-256 hash-chained event logs paired with an idempotent action ledger physically preventing duplicate mutations (e.g. double billing, duplicate API writes).
  - **Semantic Checkpoints and Environment Revalidation**: Resumes from compact, versioned state contracts rather than lossy conversation dumps, enforcing staleness propagation across external dependency graphs before execution resumes.
  - **Provenance-Aware State and Seven Recovery Modes**: Every fact carries its origin; agent-reported progress is marked `REQUIRES_REVIEW` (never self-certifying) with sealed next-action recovery contracts.
  - **Secure Planning Loop and Drift Detection**: Two-signal observation verification escalates high-risk branches, with scheduled periodic revalidation catching mid-run environment drift within one cycle.
  - **Deny-by-Default MCP Server (13 Tools)**: Native drop-in integration for Claude Code, Cursor, and Anthropic toolchains with sub-second deterministic rollbacks.
  - **Framework Adapters and Wire Sidecar**: Native integrations for LangGraph, LangChain, OpenAI Agents SDK, and an HTTP sidecar bridge with OpenAPI wire conformance for non-Python agents.
  - **Rigorous Battle Testing**: 4,230+ collected tests and 14 Phase 6 recovery scenarios 100% verified inside live Claude Code agent sessions; automated Docker builds on GHCR and interactive web demo.

- **[SNAGLINE](https://github.com/Cyrax321/SNAGLINE)** · [[Documentation](https://cyrax321.github.io/SNAGLINE/)] · [[PyPI](https://pypi.org/project/snagline/)]  
  *Zero-dependency, microsecond-scale real-time failure detection and guardrails for LLM agents.*  
  **MIT · Python 3.10+ · 13★ · 9 forks · 11 contributors · Zero dependencies · 1.70 - 2.43 μs median latency**
  
  Eliminates the silent budget-burn problem: catches infinite loops, tool thrashing, latency spikes, and reasoning collapse in real time in <1ms without expensive LLM-as-a-judge calls.
  - **Microsecond-Scale Zero Overhead**: Runs $O(1)$ amortized statistical detectors using strictly the Python standard library, benchmarked at **1.70 - 2.43 μs median / 27.71 μs p99** over 200,000 synthetic steps on Apple Silicon.
  - **Deterministic Multi-Vector Anomaly Trapping**: Real-time detection across infinite loops (sliding-window novelty), error cascades, statistical CUSUM latency regressions, semantic goal drift, tool meltdown/entropy collapse, and token runaway.
  - **Universal Framework Interoperability**: Zero vendor lock-in. Drop-in companion for LangGraph, LangChain, AutoGen, CrewAI, and custom raw Python loops, with native HTTP sidecar bridges for non-Python agents (Claude Code, OpenClaw, Hermes).

- **[snapjudge](https://github.com/Cyrax321/snapjudge)**  
  *Fast, non-autoregressive System-1 decision engine in pure C++17.*  
  Answers typed questions (choice, score, noun) with calibrated probabilities in a single forward pass, delivering sub-millisecond execution with zero GPU dependencies.

- **[kibo-v7-](https://github.com/Cyrax321/kibo-v7-)**  
  *Career orchestration platform.*  
  TypeScript, React 18, Vite, TanStack Query, PostgreSQL with Supabase Realtime sub-100ms CDC, Tailwind CSS, Shadcn UI, Recharts for garden graphs and leaderboards, v5.0.0 MIT.

#### Community and Open Source Contributions

Both CONTINUUM and SNAGLINE are community-driven, active open-source projects welcoming developers, researchers, and maintainers worldwide. Whether you want to add new recovery scenarios, optimize statistical anomaly heuristics, integrate new agent frameworks, or improve documentation and tests, contributions are warmly welcomed. Check out the open issues, RFCs, and contribution guidelines in each repository to get involved.

---

### 2. Task-Specific Sovereign Models and Domain Specialization

Engineering specialized, sample-efficient models designed exclusively for high-stakes operational domains, runnable on local or private infrastructure with zero external data egress. All 16 open-weight models are published on **[Hugging Face (`Cyrax321`)](https://huggingface.co/Cyrax321)**.

- **[MIEU-M1 Model Family](https://github.com/Cyrax321/mieu)** · [[MIEU-M1-Nano (HF)](https://huggingface.co/Cyrax321/MIEU-M1-Nano)] · [[MIEU-M1-Mini (HF)](https://huggingface.co/Cyrax321/MIEU-M1-Mini)] · [[GitHub Codebase](https://github.com/Cyrax321/mieu)]  
  *Bi-temporal agent memory model family for consumer CPU, edge, and low-VRAM deployment.*  
  **Apache 2.0 · 149M Gatekeeper + 600M Consolidator (749M pipeline) · PyTorch / ONNX / GGUF (`F16`, `Q4_K_M`, `Q8_0`)**
  - **[MIEU-M1-Nano](https://huggingface.co/Cyrax321/MIEU-M1-Nano)** (`149M`): Multi-task encoder-side salience gatekeeper, `256`-d dense bi-encoder, pairwise conflict reranker, and `4 -> 16 -> 1` state-conditioned novelty gate (`Alibaba-NLP/gte-modernbert-base`).
  - **[MIEU-M1-Mini](https://huggingface.co/Cyrax321/MIEU-M1-Mini)** (`600M`): Causal bi-temporal memory consolidator trained with SFT, on-policy Verifier-Guided DPO (VO-DPO), and Contrastive DPO regularization (`Qwen/Qwen3-0.6B`), emitting `E-R-V-T-v1` JSON operations (`ADD`, `UPDATE`, `DELETE`, `NOOP`) with soft invalidation (`t_valid`, `t_invalid`, `t_ingested`).

- **[Twinkie-2B](https://huggingface.co/Cyrax321/twinkie-2b)**  
  *Child-safety and educational conversational assistant (`Qwen/Qwen3.5-2B`, LoRA + GGUF).*  
  **Source-Available · Conversational Safety & Education · Safetensors + GGUF**

- **[TUI-Voice-Mini-ML](https://huggingface.co/Cyrax321/tui-voice-mini-ml)**  
  *Compact Malayalam edge Text-to-Speech (TTS) model trained on `ai4bharat/Rasa`.*  
  **Apache 2.0 · Edge Speech Synthesis · ONNX + OpenVINO**

- **[Calibron-D1 Model Family](https://huggingface.co/Cyrax321/calibron-d1-small)** · [[Calibron-D1-Small](https://huggingface.co/Cyrax321/calibron-d1-small)] · [[Calibron-D1-Nano](https://huggingface.co/Cyrax321/calibron-d1-nano)]  
  *Offline reinforcement learning and uncertainty-estimation decision-intelligence models (MuJoCo Hopper / Edge AI).*  
  **AGPL-3.0 · PyTorch / Safetensors**

- **[RIEA-R1-Small](https://huggingface.co/Cyrax321/riea-r1-small)**  
  *Multilingual Matryoshka retrieval and quantized embedding model (`mmBERT`).*  
  **AGPL-3.0 · Dense Retrieval · ONNX + Safetensors**

- **[QwerySmith Model Family](https://github.com/Cyrax321/QwerySmith-1.0)** · [[Research Paper (PDF)](https://drive.google.com/file/d/1sN1eVn7LpOi6cLEI1euxOT2cByBoXLlg/view?usp=sharing)] · [[GitHub Codebase](https://github.com/Cyrax321/QwerySmith-1.0)]  
  *Production Text-to-SQL research pipeline and self-healing autonomous database agent (Qwen3-4B base foundation + QLoRA via Unsloth and TRL).*  
  **MIT · Python 3.10+ · 88.5% In-Dist Acc · 55.7% Enterprise Acc (+43 wins vs 18 losses on Gretel, p=0.0019) · Zero-Shot Reasoning**
  
  Addresses single-source catastrophic overfitting in domain-adapted LLMs by engineering a balanced multi-source curriculum (`b-mc2` + `gretelai`), enforcing leak-proof split carving, and formalizing the Few-Shot Paradox. Ships with an interactive, autonomous CLI agent featuring schema introspection and execution-guided self-healing error recovery.
  
  - **QwerySmith 2.0 (Multi-Seed Development)**:
    - [QwerySmith-2.0-dev-seed1](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed1): Multi-seed training checkpoint (Seed 1) for enterprise SQL reasoning and variance control.
    - [QwerySmith-2.0-dev-seed2](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed2): Multi-seed training checkpoint (Seed 2) for cross-split generalization.
    - [QwerySmith-2.0-dev-seed3](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed3): Multi-seed training checkpoint (Seed 3) for ensembling and variance minimization.
  - **QwerySmith 1.1**:
    - [LoRA Adapter](https://huggingface.co/Cyrax321/QwerySmith-1.1/tree/main): 132 MB parameter-efficient adapter weights trained on balanced multi-source curriculum.
    - [Merged Model](https://huggingface.co/Cyrax321/QwerySmith-1.1-Merged): Full 16-bit standalone model for vLLM, TGI, and Transformers.
    - [GGUF Quantized Model](https://huggingface.co/Cyrax321/QwerySmith-1.1-GGUF/tree/main): Quantized 4-bit (`q4_k_m`) model for local offline inference via Ollama and llama.cpp.
  - **QwerySmith 1.0**:
    - [LoRA Adapter](https://huggingface.co/Cyrax321/QwerySmith-1.0): 132 MB parameter-efficient adapter weights (single-source training).
    - [Merged Model](https://huggingface.co/Cyrax321/QwerySmith-1.0-Merged): Standalone 16-bit model checkpoint.
    - [GGUF Quantized Model](https://huggingface.co/Cyrax321/QwerySmith-1.0-GGUF): Quantized 4-bit (`q4_k_m`) model for local offline inference.

- **[maya-healthcare-llm](https://github.com/Cyrax321/maya-healthcare-llm)**  
  *Research-grade sovereign healthcare operations LLM.*  
  Reproducible, production-oriented fine-tuning and evaluation suite specializing in non-clinical hospital administration, bed occupancy forecasting, workforce rostering, and operating room logistics.

<details>
<summary>View Full Hugging Face Model Directory (16 Published Models)</summary>

| Model | Domain / Role | Formats | License | Link |
|:------|:--------------|:--------|:--------|:-----|
| **MIEU-M1-Nano** | Agent Memory Gatekeeper, Reranker & Bi-Encoder (`149M`) | FP32, FP16, ONNX | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/MIEU-M1-Nano) |
| **MIEU-M1-Mini** | Bi-Temporal Memory Consolidator (`600M`) | FP32, FP16, GGUF | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/MIEU-M1-Mini) |
| **Twinkie-2B** | Child-Safety & Education Assistant (`2B`) | Safetensors, GGUF | Source-Available | [HF](https://huggingface.co/Cyrax321/twinkie-2b) |
| **TUI-Voice-Mini-ML** | Malayalam Edge Text-to-Speech | ONNX, OpenVINO | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/tui-voice-mini-ml) |
| **Calibron-D1-Small** | Offline RL & Uncertainty Decision Intelligence | Safetensors | AGPL-3.0 | [HF](https://huggingface.co/Cyrax321/calibron-d1-small) |
| **Calibron-D1-Nano** | Edge Offline RL & Uncertainty Decision Intelligence | Safetensors | AGPL-3.0 | [HF](https://huggingface.co/Cyrax321/calibron-d1-nano) |
| **RIEA-R1-Small** | Multilingual Matryoshka Retrieval Embeddings | ONNX, Safetensors | AGPL-3.0 | [HF](https://huggingface.co/Cyrax321/riea-r1-small) |
| **QwerySmith-2.0-dev-seed1** | RAG & Citation-Grounded Text-to-SQL (`8B`, Seed 1) | PEFT LoRA | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed1) |
| **QwerySmith-2.0-dev-seed2** | RAG & Citation-Grounded Text-to-SQL (`8B`, Seed 2) | PEFT LoRA | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed2) |
| **QwerySmith-2.0-dev-seed3** | RAG & Citation-Grounded Text-to-SQL (`8B`, Seed 3) | PEFT LoRA | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed3) |
| **QwerySmith-1.1** | Multi-Source Text-to-SQL (`4B` LoRA) | PEFT LoRA | MIT | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.1) |
| **QwerySmith-1.1-Merged** | Multi-Source Text-to-SQL (`4B` Merged) | Safetensors | — | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.1-Merged) |
| **QwerySmith-1.1-GGUF** | Multi-Source Text-to-SQL (`4B` Quantized) | GGUF | — | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.1-GGUF) |
| **QwerySmith-1.0** | Text-to-SQL (`4B` LoRA) | PEFT LoRA | MIT | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.0) |
| **QwerySmith-1.0-Merged** | Text-to-SQL (`4B` Merged) | Safetensors | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.0-Merged) |
| **QwerySmith-1.0-GGUF** | Text-to-SQL (`4B` Quantized) | GGUF | — | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.0-GGUF) |

</details>

---

### 3. Computer Vision and Rare Disease Imaging

- **[wave-coAtNet](https://github.com/Cyrax321/wave-coAtNet)**  
  *Wavelet-enhanced hybrid CNN-Transformer with 2D Discrete Wavelet Transform (DWT) subband decomposition.*  
  Features MBConv depthwise separable convolution, cross-attention, relative position bias, and prototype selection. Evaluated on 13 model benchmarks with 5-fold cross-validation, achieving 0.942 Quadratic Weighted Kappa across rare ichthyosis subtypes.

- **[H-CoAtNet-Ichthyosis](https://github.com/Cyrax321/H-CoAtNet-Ichthyosis)**  
  *Hierarchical hybrid CNN-Transformer for 5 ichthyosis subtypes.*  
  Benchmarked on 1,580 clinical images using PyTorch and timm, integrating convolutional stems with transformer blocks and squeeze-and-excitation modules.

- **HI-MobileNet** · [[IEEE Publication](https://ieeexplore.ieee.org/document/11332605)] · [[Codebase](https://github.com/Cyrax321/H-CoAtNet-Ichthyosis-Models)]  
  *MobileNetV2 architecture for Harlequin Ichthyosis classification.*  
  IEEE DOI 11332605, achieving 99.96% accuracy on clinical diagnostic subsets.

- **[H-CoAtNet-Ichthyosis-Classification](https://github.com/Cyrax321/H-CoAtNet-Ichthyosis-Classification)**  
  *Training and evaluation harness for WaveCoAtNet architectures.*  
  Supports 7 pretrained and scratch baselines with automated stratified validation splits.

---

### 4. Temporal Modeling and Video Analysis

- **HAR from Video** · [[IEEE PICC 2025 Publication](https://ieeexplore.ieee.org/document/11291542)] · [[Codebase](https://github.com/Cyrax321/HAR-Sample-Efficient-Activity-Recognition)]  
  *Sample-efficient 7-class human activity recognition benchmark.*  
  IEEE PICC 2025 DOI 11291542. Evaluated on 1,113 videos using CNN-LSTM architectures reaching 96.23% classification accuracy in Python, TensorFlow, and PyTorch.

---

### 5. High-Performance Algorithms and Compact Data Structures

- **[SPPS-Mac-Os-Code-Base](https://github.com/Cyrax321/SPPS-Mac-Os-Code-Base)**  
  *Succinct Path Partition Serialization: Bijective O(n) tree serialization.*  
  Benchmarked on Apple M1 arm64 across 8 memory blocks versus LOUDS, FlatBuffers, and Protobuf. ESA 2026 Track E submission.

- **[spps-linux-experiment-results](https://github.com/Cyrax321/spps-linux-experiment-results)**  
  *Cross-platform algorithmic validation on AMD EPYC 7763 Ubuntu 24.04.*  
  12,006 of 12,006 test suites verified passing (100% deterministic conformance).

- **[spps-experiments](https://github.com/Cyrax321/spps-experiments)**  
  *ESA 2026 submission benchmarks on AMD Ryzen 5 7235HS platform.*

---

### 6. Open Source Core Contributions

- **[tensorflow](https://github.com/tensorflow/tensorflow)** (197,312 stars, 76,097 forks)  
  Core contributions in upstream TensorFlow across tensor math, gradient stability, and XLA compilers. Fork: [Cyrax321/tensorflow](https://github.com/Cyrax321/tensorflow) (24 merged and upstream fixes).

  - fix-weighted-moments-tensor-axes: [#122402](https://github.com/tensorflow/tensorflow/pull/122402) - Fix TypeError when axes is Tensor or ndarray. Normalize via constant_value and tolist. Add 3 tests.
  - fix-linalg-det-singular-gradient: [#122823](https://github.com/tensorflow/tensorflow/pull/122823) - Fix singular matrix crash. Use SVD det times A inverse H plus pinv instead of matrix_inverse.
  - fix-topk-grad-int64-dtype: [branch](https://github.com/Cyrax321/tensorflow/tree/fix-topk-grad-int64-dtype) - Fix hardcoded int32 offset. Use dynamic index_type for top_k.
  - fix-grappler-argmax-saturating-ops: [#122826](https://github.com/tensorflow/tensorflow/pull/122826) - Fix wrong results for saturating ops in float32.
  - fix-igamma-domain-nan: [#124927](https://github.com/tensorflow/tensorflow/pull/124927) - Fix domain check for NaN boundary handling.

  <details>
  <summary>View all 24 fixes</summary>

  - fix-weighted-moments-tensor-axes: [#122402](https://github.com/tensorflow/tensorflow/pull/122402)
  - fix-linalg-det-singular-gradient: [#122823](https://github.com/tensorflow/tensorflow/pull/122823)
  - fix-topk-grad-int64-dtype: [branch](https://github.com/Cyrax321/tensorflow/tree/fix-topk-grad-int64-dtype)
  - fix-grappler-argmax-saturating-ops: [#122826](https://github.com/tensorflow/tensorflow/pull/122826)
  - fix-igamma-domain-nan: [#124927](https://github.com/tensorflow/tensorflow/pull/124927)
  - fix-grappler-reciprocal-involution: [#123195](https://github.com/tensorflow/tensorflow/pull/123195)
  - fix-floordiv-negative-infinity: [#123862](https://github.com/tensorflow/tensorflow/pull/123862)
  - fix-resource-sparse-adagrad-dtype-mismatch: [#124233](https://github.com/tensorflow/tensorflow/pull/124233)
  - fix-xla-transpose-negative-perm: [#124586](https://github.com/tensorflow/tensorflow/pull/124586)
  - fix-xla-tensorarray-unstack-scalar: [#124929](https://github.com/tensorflow/tensorflow/pull/124929)
  - fix-numpy-cross-xla-static-shape: [#124588](https://github.com/tensorflow/tensorflow/pull/124588)
  - fix-mlir-reciprocal-involution: [#123282](https://github.com/tensorflow/tensorflow/pull/123282)
  - fix-igamma-grad-nan-boundary: [#123803](https://github.com/tensorflow/tensorflow/pull/123803)
  - fix-cumulative-logsumexp-nan: [#115554](https://github.com/tensorflow/tensorflow/pull/115554)
  - fix-speech-commands-exception-types: [#117858](https://github.com/tensorflow/tensorflow/pull/117858)
  - fix-speech-commands-python-idioms: [#117894](https://github.com/tensorflow/tensorflow/pull/117894)
  - fix-tools-exception-types: [#117895](https://github.com/tensorflow/tensorflow/pull/117895)
  - fix-generic-exceptions-python: [#117860](https://github.com/tensorflow/tensorflow/pull/117860)
  - fix-cmake-overridable-fetchcontent-doc: [#124407](https://github.com/tensorflow/tensorflow/pull/124407)
  - fix-doc-typos: [#124450](https://github.com/tensorflow/tensorflow/pull/124450)
  - fix-misc-typos: [#115560](https://github.com/tensorflow/tensorflow/pull/115560)
  - fix-posixpath-sys-path: [#115551](https://github.com/tensorflow/tensorflow/pull/115551)
  - fix/weighted-moments-tensor-axes: [#122402](https://github.com/tensorflow/tensorflow/pull/122402)
  - revert-115560-fix-misc-typos: [branch](https://github.com/Cyrax321/tensorflow/tree/revert-115560-fix-misc-typos)

  </details>

---

## Engineering and AI Workflow

I actively experiment with state of the art foundation models, coding agents, and multi-agent workflows. My development methodology pairs agentic execution with human oversight: system architectures, invariant tests, and complex edge cases are designed, steered, and reviewed by me, while autonomous agents accelerate implementation, exploration, and refactoring loops. This human-in-the-loop workflow allows me to prototype rapidly, test novel research hypotheses, and maintain rigorous engineering standards across codebases.

---

## Get in Touch

Portfolio: https://anandhupshaji.me · Hugging Face: https://huggingface.co/Cyrax321 · LinkedIn: https://linkedin.com/in/anandhupshaji · Email: cyrax8590@gmail.com
