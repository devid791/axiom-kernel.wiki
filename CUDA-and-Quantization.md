# CUDA and Quantization

Axiom is written around native C++17 and CUDA execution. The public build is
optimized for NVIDIA Blackwell-class GPUs and supports explicit architecture
selection through `CUDA_ARCH`.

## Public numeric paths

- NVIDIA NVFP4 / E2M1 primitives
- FP8 E4M3 paths
- BF16 execution and accumulation paths
- Fused MoE building blocks
- Device-side attention and projection kernels

## Build example

```sh
make CUDA_ARCH=sm_120
```

The architecture flag must match the target GPU. A successful compilation is
not a substitute for validating a model checkpoint and its tensor layouts.

## FlashInfer

FlashInfer headers are vendored under their upstream license. The applicable
license and notice are preserved under `third_party/flashinfer` in the source
repository.

## Reproducibility

Record the following for a performance or correctness result:

- GPU model and driver;
- CUDA Toolkit and compiler versions;
- `CUDA_ARCH`;
- model family, checkpoint and quantization;
- sampling and speculative-decoding settings;
- input and output token counts;
- Axiom commit and release manifest.
