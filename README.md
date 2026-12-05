# Hi, I'm [Beans (Anandhu P Shaji)](https://github.com/Cyrax321)

[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-Cyrax321%20(16%20Models)-yellow)](https://huggingface.co/Cyrax321)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-24%20Core%20Fixes-FF6F00?logo=tensorflow&logoColor=white)](https://github.com/Cyrax321/tensorflow)
[![Portfolio](https://img.shields.io/badge/Portfolio-anandhupshaji.me-blue)](https://anandhupshaji.me)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-anandhupshaji-0A66C2)](https://linkedin.com/in/anandhupshaji)

I am an ML systems engineer, TensorFlow core contributor, and founder building an independent AI lab dedicated to **Sovereign Machine Intelligence**.

I believe every individual deserves uncompromising privacy without diluting themselves into centralized systems, and every organization must own sovereign AI: models, data, and agent runtimes they govern locally, without leaking proprietary state to cloud monopolies.

Centralized AI stacks are fundamentally brittle and insecure. Real-world autonomy requires three co-designed layers:
- **Execution Harnesses That Do Not Break**: Deterministic runtimes with cryptographic event hashing, immutable action ledgers, and semantic checkpoints.
- **Bi-Temporal Agent Memory**: Lightweight gatekeepers, hybrid retrievers, and structured consolidators that preserve historical validity without context bloat.
- **Task-Specific Sovereign Models**: Lean, domain-specialized architectures runnable privately offline or on-premises with zero external data egress.

---

## At a Glance

| Pillar | Highlights | Links |
|:-------|:-----------|:------|
| **Agent Infrastructure** | `CONTINUUM` (4,230+ tests) · `SNAGLINE` (1.70 - 2.43 μs) · `snapjudge` (C++17) | [CONTINUUM](https://github.com/Cyrax321/CONTINUUM) · [SNAGLINE](https://github.com/Cyrax321/SNAGLINE) |
| **Open-Weight Models (16 on HF)** | `MIEU-M1` · `Twinkie-2B` · `TUI-Voice-Mini-ML` · `Calibron-D1` · `RIEA-R1` · `QwerySmith` | [huggingface.co/Cyrax321](https://huggingface.co/Cyrax321) |
| **Research & Publications** | 2 IEEE Papers (DOI `11332605`, `11291542`) · `wave-coAtNet` (0.942 QWK) · ESA 2026 (`SPPS`) | [IEEE HI-MobileNet](https://ieeexplore.ieee.org/document/11332605) · [IEEE HAR](https://ieeexplore.ieee.org/document/11291542) |
| **Core Open Source** | 24 upstream tensor math, gradient stability & XLA compiler fixes in `tensorflow/tensorflow` | [Cyrax321/tensorflow](https://github.com/Cyrax321/tensorflow) |

**Quick Jump:** [Agent Runtimes & Memory](#1-sovereign-agent-runtimes-memory-and-guardrails) · [Open-Weight Models (16)](#2-open-weight-models-huggingface--domain-specialization) · [Vision & Video](#3-computer-vision-medical-imaging-and-video-analysis) · [Algorithms](#4-algorithms-and-compact-data-structures) · [TensorFlow Core](#5-open-source-core-contributions)

---

## 1. Sovereign Agent Runtimes, Memory, and Guardrails

Production infrastructure for long-horizon autonomous agents: verifiable crash recovery, microsecond anomaly trapping, bi-temporal memory, and single-pass decision engines.

### <span style="color:#22c55e">Currently shipping realtime open source</span> <img src="assets/blinking-dot.gif" width="10" height="10" alt="live" style="vertical-align:middle">

- **[CONTINUUM](https://github.com/Cyrax321/CONTINUUM)** · [[Live Demo](https://continuum-nu-six.vercel.app)] · [[PyPI](https://pypi.org/project/continuum-agent/)] · [[Docker GHCR](https://github.com/Cyrax321/CONTINUUM/pkgs/container/continuum)]  
  *Production-grade infrastructure for verifiable semantic recovery of long-running autonomous AI agents.*  
  **Apache 2.0 · Python 3.11+ · 28★ · 55 forks · 58 contributors · 4,230+ tests · 14 Phase 6 recovery scenarios**
  - **Zero Side-Effect Duplication**: SHA-256 hash-chained event logs paired with an idempotent action ledger preventing duplicate mutations.
  - **Semantic Checkpoints & Revalidation**: Resumes from compact, versioned state contracts with staleness propagation and seven recovery modes (`REQUIRES_REVIEW` provenance).
  - **Deny-by-Default MCP Server (13 Tools) & Adapters**: Native support for Claude Code, Cursor, LangGraph, LangChain, OpenAI Agents SDK, and an HTTP OpenAPI sidecar.

- **[SNAGLINE](https://github.com/Cyrax321/SNAGLINE)** · [[Documentation](https://cyrax321.github.io/SNAGLINE/)] · [[PyPI](https://pypi.org/project/snagline/)]  
  *Zero-dependency, microsecond-scale real-time failure detection and guardrails for LLM agents.*  
  **MIT · Python 3.10+ · 13★ · 9 forks · 11 contributors · Zero dependencies · 1.70 - 2.43 μs median latency**
  - **Microsecond Overhead**: $O(1)$ amortized statistical detectors using strictly the Python standard library (**1.70 - 2.43 μs median / 27.71 μs p99** over 200k steps on Apple Silicon).
  - **Multi-Vector Anomaly Trapping**: Detects infinite loops, error cascades, CUSUM latency regressions, semantic goal drift, tool entropy collapse, and token runaway.
  - **Universal Interoperability**: Drop-in companion for LangGraph, LangChain, AutoGen, CrewAI, and HTTP sidecars (Claude Code, OpenClaw, Hermes).

- **[MIEU (`MIEU-M1-Nano` & `MIEU-M1-Mini`)](https://github.com/Cyrax321/mieu)** · [[MIEU-M1-Nano (HF)](https://huggingface.co/Cyrax321/MIEU-M1-Nano)] · [[MIEU-M1-Mini (HF)](https://huggingface.co/Cyrax321/MIEU-M1-Mini)]  
  *Lightweight bi-temporal agent memory architecture decoupling gating/retrieval (`149M`) from structured state consolidation (`600M`).*  
  **Apache 2.0 · 749M Pipeline · PyTorch / ONNX / GGUF (`F16`, `Q4_K_M`, `Q8_0`) · SQLite FTS5 + Dense RRF**
  - **Stage 1a / 1.5 / 1b (`MIEU-M1-Nano`)**: Scores turn salience, generates `256`-d L2-normalized embeddings, cross-scores candidate conflicts, and gates redundant writes via a state-conditioned `4 -> 16 -> 1` MLP.
  - **Stage 2 (`MIEU-M1-Mini`)**: Trained with SFT, on-policy Verifier-Guided DPO (VO-DPO), and Contrastive DPO to emit deterministic `E-R-V-T-v1` JSON operations (`ADD`, `UPDATE`, `DELETE`, `NOOP`) with soft invalidation (`t_valid`, `t_invalid`, `t_ingested`).

- **[snapjudge](https://github.com/Cyrax321/snapjudge)**  
  *Fast, non-autoregressive System-1 decision engine in pure C++17.*  
  Answers typed questions (choice, score, noun) with calibrated probabilities in a single forward pass at sub-millisecond latency with zero GPU dependencies.

- **[kibo-v7-](https://github.com/Cyrax321/kibo-v7-)**  
  *Career orchestration platform (`v5.0.0`, MIT).*  
  TypeScript, React 18, Vite, TanStack Query, PostgreSQL with Supabase Realtime sub-100ms CDC, Tailwind CSS, Shadcn UI, and Recharts.

---

## 2. Open-Weight Models (Hugging Face & Domain Specialization)

16 specialized models published on **[huggingface.co/Cyrax321](https://huggingface.co/Cyrax321)** across agent memory, text-to-SQL, edge speech, conversational safety, and offline reinforcement learning.

### 2A. Agent Memory & Dense Retrieval
- **[MIEU-M1-Nano](https://huggingface.co/Cyrax321/MIEU-M1-Nano)** (`149M`, Apache-2.0): Multi-task gatekeeper, conflict reranker, and `256`-d bi-encoder (`Alibaba-NLP/gte-modernbert-base`) in FP32, FP16, and ONNX.
- **[MIEU-M1-Mini](https://huggingface.co/Cyrax321/MIEU-M1-Mini)** (`600M`, Apache-2.0): Bi-temporal `E-R-V-T-v1` JSON consolidator (`Qwen/Qwen3-0.6B`) in FP32, FP16, and GGUF (`F16`, `Q4_K_M`, `Q8_0`).
- **[RIEA-R1-Small](https://huggingface.co/Cyrax321/riea-r1-small)** (AGPL-3.0): Multilingual Matryoshka retrieval and quantized ONNX embeddings (`mmBERT`).

### 2B. Edge Speech & Conversational Safety
- **[Twinkie-2B](https://huggingface.co/Cyrax321/twinkie-2b)** (`Qwen/Qwen3.5-2B`, Source-Available): Child-safety and educational conversational assistant in Safetensors + GGUF.
- **[TUI-Voice-Mini-ML](https://huggingface.co/Cyrax321/tui-voice-mini-ml)** (Apache-2.0): Compact Malayalam edge Text-to-Speech (TTS) model trained on `ai4bharat/Rasa`, exported to ONNX and OpenVINO.

### 2C. Text-to-SQL & Enterprise Reasoning (`QwerySmith`)
- **[QwerySmith Model Family](https://github.com/Cyrax321/QwerySmith-1.0)** · [[Research Paper (PDF)](https://drive.google.com/file/d/1sN1eVn7LpOi6cLEI1euxOT2cByBoXLlg/view?usp=sharing)] · [[GitHub Codebase](https://github.com/Cyrax321/QwerySmith-1.0)]  
  *Production Text-to-SQL research pipeline and self-healing autonomous database agent (`Qwen3-4B` / `Qwen3-8B` + QLoRA).*  
  **MIT · 88.5% In-Dist Acc · 55.7% Enterprise Acc (+43 wins vs 18 losses on Gretel, p=0.0019)**
  - **QwerySmith 2.0 (8B, Multi-Seed RAG & Citation-Grounded)**: [Seed 1](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed1) · [Seed 2](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed2) · [Seed 3](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed3)
  - **QwerySmith 1.1 (4B, Multi-Source Curriculum)**: [LoRA Adapter](https://huggingface.co/Cyrax321/QwerySmith-1.1) · [Merged FP16](https://huggingface.co/Cyrax321/QwerySmith-1.1-Merged) · [GGUF (`Q4_K_M`)](https://huggingface.co/Cyrax321/QwerySmith-1.1-GGUF)
  - **QwerySmith 1.0 (4B, Single-Source Baseline)**: [LoRA Adapter](https://huggingface.co/Cyrax321/QwerySmith-1.0) · [Merged FP16](https://huggingface.co/Cyrax321/QwerySmith-1.0-Merged) · [GGUF (`Q4_K_M`)](https://huggingface.co/Cyrax321/QwerySmith-1.0-GGUF)

### 2D. Decision Intelligence, Offline RL & Healthcare
- **[Calibron-D1 Family](https://huggingface.co/Cyrax321/calibron-d1-small)** (AGPL-3.0): [Calibron-D1-Small](https://huggingface.co/Cyrax321/calibron-d1-small) & [Calibron-D1-Nano](https://huggingface.co/Cyrax321/calibron-d1-nano) — offline RL and uncertainty-estimation decision-intelligence models (MuJoCo Hopper / Edge AI).
- **[maya-healthcare-llm](https://github.com/Cyrax321/maya-healthcare-llm)**: Sovereign healthcare operations fine-tuning and evaluation suite for hospital administration, bed occupancy forecasting, workforce rostering, and OR logistics.

<details>
<summary>Complete Hugging Face Model Directory (All 16 Published Models)</summary>

| Category | Model | Size / Base | Formats | License | Link |
|:---------|:------|:------------|:--------|:--------|:-----|
| Agent Memory | **MIEU-M1-Nano** | `149M` (`gte-modernbert-base`) | FP32, FP16, ONNX | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/MIEU-M1-Nano) |
| Agent Memory | **MIEU-M1-Mini** | `600M` (`Qwen3-0.6B`) | FP32, FP16, GGUF | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/MIEU-M1-Mini) |
| Retrieval | **RIEA-R1-Small** | `mmBERT` | ONNX, Safetensors | AGPL-3.0 | [HF](https://huggingface.co/Cyrax321/riea-r1-small) |
| Safety / Chat | **Twinkie-2B** | `2B` (`Qwen3.5-2B`) | Safetensors, GGUF | Source-Available | [HF](https://huggingface.co/Cyrax321/twinkie-2b) |
| Edge Speech | **TUI-Voice-Mini-ML** | Malayalam TTS (`ai4bharat/Rasa`) | ONNX, OpenVINO | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/tui-voice-mini-ml) |
| Offline RL | **Calibron-D1-Small** | Decision Intelligence | Safetensors | AGPL-3.0 | [HF](https://huggingface.co/Cyrax321/calibron-d1-small) |
| Offline RL | **Calibron-D1-Nano** | Edge Decision Intelligence | Safetensors | AGPL-3.0 | [HF](https://huggingface.co/Cyrax321/calibron-d1-nano) |
| Text-to-SQL | **QwerySmith-2.0-dev-seed1** | `8B` (`Qwen3-8B` LoRA) | PEFT LoRA | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed1) |
| Text-to-SQL | **QwerySmith-2.0-dev-seed2** | `8B` (`Qwen3-8B` LoRA) | PEFT LoRA | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed2) |
| Text-to-SQL | **QwerySmith-2.0-dev-seed3** | `8B` (`Qwen3-8B` LoRA) | PEFT LoRA | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/QwerySmith-2.0-dev-seed3) |
| Text-to-SQL | **QwerySmith-1.1** | `4B` (`Qwen3-4B` LoRA) | PEFT LoRA | MIT | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.1) |
| Text-to-SQL | **QwerySmith-1.1-Merged** | `4B` (`Qwen3-4B`) | Safetensors | — | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.1-Merged) |
| Text-to-SQL | **QwerySmith-1.1-GGUF** | `4B` (`Qwen3-4B`) | GGUF | — | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.1-GGUF) |
| Text-to-SQL | **QwerySmith-1.0** | `4B` (`Qwen3-4B` LoRA) | PEFT LoRA | MIT | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.0) |
| Text-to-SQL | **QwerySmith-1.0-Merged** | `4B` (`Qwen3-4B`) | Safetensors | Apache-2.0 | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.0-Merged) |
| Text-to-SQL | **QwerySmith-1.0-GGUF** | `4B` (`Qwen3-4B`) | GGUF | — | [HF](https://huggingface.co/Cyrax321/QwerySmith-1.0-GGUF) |

</details>

---

## 3. Computer Vision, Medical Imaging, and Video Analysis

- **[wave-coAtNet](https://github.com/Cyrax321/wave-coAtNet)**  
  *Wavelet-enhanced hybrid CNN-Transformer with 2D Discrete Wavelet Transform (DWT) subband decomposition.*  
  MBConv depthwise separable convolution, cross-attention, relative position bias, and prototype selection. Benchmarked across 13 models with 5-fold CV, achieving **0.942 Quadratic Weighted Kappa** on rare ichthyosis subtypes.

- **HI-MobileNet** · [[IEEE Publication](https://ieeexplore.ieee.org/document/11332605)] · [[Codebase](https://github.com/Cyrax321/H-CoAtNet-Ichthyosis-Models)]  
  *MobileNetV2 architecture for Harlequin Ichthyosis classification.*  
  IEEE DOI `11332605`, achieving **99.96% accuracy** on clinical diagnostic subsets.

- **[H-CoAtNet-Ichthyosis](https://github.com/Cyrax321/H-CoAtNet-Ichthyosis)** · [[Classification Harness](https://github.com/Cyrax321/H-CoAtNet-Ichthyosis-Classification)]  
  *Hierarchical hybrid CNN-Transformer for 5 ichthyosis subtypes.*  
  Benchmarked on 1,580 clinical images with PyTorch and `timm` across 7 pretrained and scratch baselines.

- **HAR from Video** · [[IEEE PICC 2025 Publication](https://ieeexplore.ieee.org/document/11291542)] · [[Codebase](https://github.com/Cyrax321/HAR-Sample-Efficient-Activity-Recognition)]  
  *Sample-efficient 7-class human activity recognition benchmark.*  
  IEEE PICC 2025 DOI `11291542`. Evaluated on 1,113 videos using CNN-LSTM architectures reaching **96.23% accuracy**.

---

## 4. Algorithms and Compact Data Structures

- **[SPPS-Mac-Os-Code-Base](https://github.com/Cyrax321/SPPS-Mac-Os-Code-Base)** · [[Linux EPYC Validation](https://github.com/Cyrax321/spps-linux-experiment-results)] · [[Ryzen Benchmarks](https://github.com/Cyrax321/spps-experiments)]  
  *Succinct Path Partition Serialization: Bijective $O(n)$ tree serialization (ESA 2026 Track E submission).*  
  Benchmarked on Apple M1 `arm64`, AMD EPYC 7763 (`12,006 / 12,006` deterministic test suites passing), and AMD Ryzen 5 7235HS against LOUDS, FlatBuffers, and Protobuf.

---

## 5. Open Source Core Contributions

- **[tensorflow/tensorflow](https://github.com/tensorflow/tensorflow)** · [[Fork (`Cyrax321/tensorflow`)](https://github.com/Cyrax321/tensorflow)]  
  24 merged and upstream fixes across tensor math, gradient stability, Grappler, MLIR, and XLA compilers:
  - `fix-weighted-moments-tensor-axes`: [#122402](https://github.com/tensorflow/tensorflow/pull/122402) — Normalize tensor/ndarray axes via `constant_value` and `tolist`.
  - `fix-linalg-det-singular-gradient`: [#122823](https://github.com/tensorflow/tensorflow/pull/122823) — Fix singular matrix crash via SVD + `pinv`.
  - `fix-grappler-argmax-saturating-ops`: [#122826](https://github.com/tensorflow/tensorflow/pull/122826) — Fix saturating op outputs in `float32`.
  - `fix-igamma-domain-nan`: [#124927](https://github.com/tensorflow/tensorflow/pull/124927) — Fix domain check for NaN boundary handling.
  - `fix-topk-grad-int64-dtype`: [branch](https://github.com/Cyrax321/tensorflow/tree/fix-topk-grad-int64-dtype) — Dynamic `index_type` for `top_k` gradients.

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

I actively experiment with state-of-the-art foundation models, coding agents, and multi-agent workflows. My methodology pairs agentic execution with human oversight: system architectures, invariant tests, and edge cases are designed, steered, and reviewed by me, while autonomous agents accelerate implementation, exploration, and refactoring loops.

## Get in Touch

Portfolio: https://anandhupshaji.me · Hugging Face: https://huggingface.co/Cyrax321 · LinkedIn: https://linkedin.com/in/anandhupshaji · Email: cyrax8590@gmail.com
