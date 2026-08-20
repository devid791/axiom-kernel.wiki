# Contributing

Contributions are welcome in the public kernel scope.

## Before opening a pull request

```sh
make public-scan
make check
make CUDA_ARCH=sm_120
```

Explain the target model family, GPU architecture, numerical format and
runtime contract affected by the change. Include deterministic tests for
correctness-sensitive code and a benchmark fixture for performance changes.

## Keep out of the repository

Do not submit:

- model weights or tokenizer assets;
- credentials, SSH keys or API tokens;
- internal endpoints, hostnames or deployment manifests;
- production logs or private benchmark data;
- private serving adapters or steering packs;
- generated binaries unless a release explicitly requires them.

## Review expectations

- Preserve the family-agnostic ABI where possible.
- Keep CUDA architecture assumptions explicit.
- Document numerical precision and fallback behavior.
- Make cache residency and error paths observable.
- Keep unsupported media and capability failures explicit.
