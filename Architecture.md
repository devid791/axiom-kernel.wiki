# Architecture

Axiom separates the stable execution contract from model-family-specific
math. This allows one runtime to host multiple model families without turning
the public kernel into a model-specific wrapper.

## Main layers

1. **Public host ABI** — C++17 and C-compatible engine contracts.
2. **Family-agnostic step engine** — scheduling, execution steps and memory
   ownership independent of a particular model family.
3. **Model-family kernels** — attention, MLP, GDN, MoE, quantized projections
   and output heads implemented for each supported family.
4. **GPU memory services** — resident pages, paged KV, session storage and
   device/host tier movement.
5. **Optional media and vision paths** — image preprocessing, vision tower
   execution and explicitly gated video decoding.

## Execution flow

```text
request
  -> family/model adapter
  -> tokenizer and input preparation
  -> prefill or decode step
  -> attention / KV lookup
  -> family kernels and sampling
  -> output and telemetry contract
```

The OpenAI-compatible daemon is part of the broader Axiom project. This
public repository is the sanitized kernel source release; private serving
adapters, deployment services and network exposure are maintained separately.

## Design principles

- Keep model-family contracts explicit.
- Prefer native CUDA paths over opaque wrapper layers.
- Make memory residency and eviction observable.
- Treat optional media support as a verified capability.
- Keep credentials, production endpoints and deployment policy outside the
  public kernel.
