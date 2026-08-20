# Performance

Performance claims must be tied to a reproducible fixture. Report the GPU,
driver, CUDA version, architecture, checkpoint, quantization, sampling policy,
prompt length, output length, speculative settings and Axiom commit.

## Recorded fixture

A separate private production fixture on an RTX 5090 recorded approximately:

- 298 visible decoded tokens/s;
- about 304 internal decode tokens/s;
- 1,002-token prompt;
- 256 generated tokens;
- 33 speculative cycles.

This is a fixture-specific observation, not a universal guarantee of the
public source tree or of another GPU. Reproduce it only with matching weights,
toolchain, CUDA architecture, sampling policy and benchmark protocol.

## Recommended report

```text
GPU:
Driver / CUDA:
CUDA_ARCH:
Model family / checkpoint:
Quantization:
Reasoning profile:
Prompt tokens:
Output tokens:
Speculative path:
Axiom commit:
Prefill tok/s:
Decode tok/s:
TTFT:
```
