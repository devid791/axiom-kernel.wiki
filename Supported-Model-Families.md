# Supported Model Families

Axiom is a multi-family kernel. Qwen3.8 is a primary native integration, not
the boundary of the architecture.

## Public integration status

| Family or path | Public status |
| --- | --- |
| Qwen3.8 | Native 27B path with attention, GDN, MLP banks, NVFP4/FP8 output paths and DSpark/M8 decode support |
| Gemma-4 | Standalone reference adapter in the public source snapshot |
| Additional families | Supported through the family-agnostic ABI when a verified family-specific implementation is provided |

The public source intentionally distinguishes a reusable execution contract
from a complete model-family integration. A family should be marked supported
only after its weights, tokenizer, tensor layouts, kernels and runtime gates
have been verified together.

## Adding a family

An integration normally provides:

- model metadata and tensor layout definitions;
- tokenizer and input/output conventions;
- attention, positional encoding and KV-cache mapping;
- MLP, MoE or recurrent-state kernels as required;
- quantization and output-head support;
- vision or media paths when the family exposes them;
- deterministic smoke tests and a reproducible benchmark fixture.

Model weights and private deployment adapters do not belong in this public
repository.
