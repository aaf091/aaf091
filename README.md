<a href="https://aaf091.github.io"><img src="assets/header.svg" width="100%" alt="Aadit Anand Fadia. Software engineer working on distributed systems, agentic AI, and the security around both."></a>

I build things that have to keep working when something pushes back on them. That means message brokers and storage that survive crashes, detectors for AI agents that pretend to be people, and audio that voice-cloning models can't learn from.

I'm a new-grad engineer (MS Computer Engineering, NYU Tandon, 2026) looking for **software engineering, forward-deployed and AI engineering roles**. I'm in Brooklyn and open to relocating.

[Portfolio](https://aaf091.github.io) &nbsp;&nbsp; [LinkedIn](https://linkedin.com/in/aadit-anand-fadia) &nbsp;&nbsp; [Email](mailto:aaf9407@nyu.edu) &nbsp;&nbsp; [flinchhq.dev](https://www.flinchhq.dev/)

<br>

## Recent work

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/aaf091/good-noise/tree/ensemble-attack"><img src="assets/silsila.svg" width="100%" alt="Silsila results chart"></a>

**[good-noise / Silsila](https://github.com/aaf091/good-noise/tree/ensemble-attack)**<br>
A web service that adds adversarial noise to creators' audio so voice-cloning models can't copy the voice. It runs one ensemble attack against ECAPA-TDNN, x-vector and WavLM at the same time, with exact SNR budgets. In my tests on real zero-shot XTTS-v2 clones, it beat equally loud random noise on every held-out judge. It runs on Modal GPUs.

<sub>Python, PyTorch, SpeechBrain, Coqui XTTS, Modal</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/aaf091/flinch"><img src="assets/flinch.svg" width="100%" alt="Human and agent pointer paths"></a>

**[flinch](https://github.com/aaf091/flinch)**<br>
Detects AI agents posing as real people inside apps by looking at how a session moves and reacts. It has a capture SDK, a FastAPI scoring server and a live dashboard. A zoo of scripted bots and screenshot-driven LLM agents attacks it to test it. There's a live flinch test at [flinchhq.dev](https://www.flinchhq.dev/).

<sub>Python, FastAPI, JavaScript, Playwright, Claude API</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/aaf091/Conduit"><img src="assets/conduit.svg" width="100%" alt="Conduit log segments and fetch throughput"></a>

**[Conduit](https://github.com/aaf091/Conduit)**<br>
A message broker built from scratch with only the Go standard library. It has a durable segmented log with CRC32 and crash recovery, a binary wire protocol, and consumer groups that rebalance. Fetches use `sendfile(2)` to avoid copies, and a Claude-powered consumer agent sits on top. All tests pass with the race detector on.

<sub>Go, TCP, sendfile(2), Claude API</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/aaf091/Metadata_Service"><img src="assets/metadata.svg" width="100%" alt="Consistent-hash ring of shards"></a>

**[Metadata_Service](https://github.com/aaf091/Metadata_Service)**<br>
The metadata layer behind an S3-style object store. Keys are spread across shards with consistent hashing, and writes are versioned and conditional. Listings are sorted and merged across shards. It saves to disk with a write-ahead log and snapshots, and shards can be added or removed while it runs. It has no runtime dependencies and ships as a Docker image.

<sub>Java 21, virtual threads, Docker, GitHub Actions</sub>

</td>
</tr>
</table>

<br>

## Before that

| Project | What it does | Built with |
| :-- | :-- | :-- |
| [PriorAuthAgent](https://github.com/aaf091/PriorAuthProject) | An iOS app for healthcare prior authorisation that protects patient privacy. Gemma runs on the phone, so only de-identified JSON leaves it. Three hosted agents then match, draft and verify. | Swift, LiteRT-LM, FastAPI |
| [logFlow](https://github.com/aaf091/logFlow) | A fault-tolerant log pipeline: a Rust agent sends to a Go server over gRPC. It has backpressure, SQLite storage in WAL mode, and end-to-end latency under 100 ms. | Rust, Go, gRPC |
| [QuantLab](https://github.com/aaf091/QuantLab) | A quant platform in the style of a terminal. It covers 350k+ instruments with 14 API blueprints and 11 live analysis modules. | Flask, React, TypeScript |
| AI email SaaS | Syncs Gmail and Outlook and drafts replies through a RAG pipeline. Runs as 4 microservices on EKS. | Next.js, FastAPI, AWS EKS |
| [peak-charge](https://github.com/aaf091/peak-charge) | Predicts workplace EV charging demand from 40k sessions (AUC 0.87), with agents that watch for drift and retrain the model. | Python, scikit-learn |
| [GPT-2 kernel fusion](https://github.com/aaf091/gpt2-triton-megafusion) | Fused CUDA and Triton kernels on A100s, profiled with Nsight, plus a study of DDP scaling on 1, 2 and 4 GPUs. | CUDA, Triton, PyTorch |
| Vexn | A 7-stage npm vulnerability scanner. It surfaced 5 GitHub Security Advisories in `github/copilot-sdk`. | TypeScript, OSV.dev, Semgrep |
| ARM hardware security | Broke AES-256 on STM32 with differential power analysis and bypassed RDP Level 2 with voltage glitching. | C, Python, ChipWhisperer |

<br>

## What I work with

| Area | Tools |
| :-- | :-- |
| Languages | Python, Go, Rust, Java, Swift, C, TypeScript, SQL |
| Systems | Distributed systems, storage engines, wire protocols, concurrency, profiling, CUDA and Triton |
| AI | Multi-agent pipelines, RAG, on-device inference, adversarial ML, PyTorch |
| Backend and cloud | FastAPI, gRPC, REST, PostgreSQL, SQLite, AWS (EKS, Lambda, S3, SQS), Docker, Kubernetes |
| Frontend | React, Next.js, SwiftUI |

<br>

## Along the way

| When | What |
| :-- | :-- |
| 2026 | MS Computer Engineering, NYU Tandon, GPA 3.8 |
| 2025 to 2026 | Teaching assistant for Machine Learning and Hardware Design for Accelerators, and recitation leader for Calculus I and II, at NYU |
| 2025 | Won HackNYU (MLH) with AutoTrust, a Solana marketplace |
| 2024 to 2025 | Research assistant working on hardware Trojan detection at NYU Tandon |
| 2024 | B.Tech Electronics Engineering, VJTI Mumbai. National winner of the Smart India Hackathon (hardware) |
| 2023 | Software engineering intern on the AML/KYC platform at Citi |
| 2022 to 2024 | Team lead, GDSC VJTI |

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aaf091/aaf091/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aaf091/aaf091/output/github-contribution-grid-snake.svg">
  <img alt="Contribution graph being eaten by a snake, regenerated daily" src="https://raw.githubusercontent.com/aaf091/aaf091/output/github-contribution-grid-snake.svg" width="100%">
</picture>
