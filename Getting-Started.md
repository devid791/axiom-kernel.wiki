# Getting Started

This page describes the reproducible build path for the public Axiom Kernel
source release.

## Requirements

- Linux or another CUDA-capable platform
- A C++17 compiler
- CUDA Toolkit with `nvcc`
- A CUDA architecture selected explicitly, for example `sm_120`
- JPEG, PNG and WebP development libraries for the image preprocessor
- Optional FFmpeg development libraries for the video-container decoder

The public repository does not contain model weights or tokenizer assets.
Those assets must be supplied separately and verified before use.

## Clone and build

```sh
git clone https://github.com/devid791/axiom-kernel.git
cd axiom-kernel
make CUDA_ARCH=sm_120
```

## Verification

```sh
make check
make public-scan
```

The public scan checks for credentials, private network identities, private
paths, activation-steering implementation and unpublished model artifacts.

## Optional media support

Image preprocessing is part of the public vision path. Video-container
decoding is optional and must be enabled only when the FFmpeg development
toolchain has been verified:

```sh
make CUDA_ARCH=sm_120 MEDIA=1
```

Unsupported video containers return an explicit error rather than being
silently accepted.
