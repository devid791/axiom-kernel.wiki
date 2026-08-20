Welcome to the axiom-kernel wiki!

# Axiom Kernel

Axiom is an owned GPU inference kernel and a multi-family,
OpenAI-compatible inference daemon, written and owned by Davide Zenati.

It is not vLLM, llama.cpp, GGML, or a fork of any of them.

Axiom is designed to support multiple model families through reusable
C++17/CUDA execution primitives, model-specific kernels and a stable
family-agnostic engine interface.

## Highlights

- Native C++17/CUDA GPU inference
- NVIDIA Blackwell-oriented execution
- Multi-family model architecture
- NVFP4, FP8, BF16 and fused MoE primitives
- FlashInfer integration
- Paged KV cache with VRAM and NVMe tiers
- YaRN-compatible long-context plumbing
- Vision preprocessing and model vision paths
- Seven reasoning profiles
- C++ swarm and scheduling primitives
- MIT-licensed source

## Public release scope

This repository contains the sanitized Axiom Kernel source.

Model weights, credentials, private endpoints, production services,
private serving adapters and deployment infrastructure are intentionally
excluded.

Qwen3.8 is one native integration, not the limit of Axiom. The kernel is
designed to support the model families implemented by Axiom.

## Community

Try it, benchmark it, improve it and contribute back.

Axiom is built to be explored, extended and pushed further.