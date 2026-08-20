# Releases and Licensing

## Release contents

Each public release should identify:

- release identifier and source commit;
- artifact and configuration hashes;
- checkpoint hashes when checkpoints are distributed separately;
- build, scan and test gate results;
- installed paths, if any;
- health and capability snapshot.

The public source release does not include model weights, credentials,
internal endpoints, private service binaries or production deployment files.

## License

Axiom-owned source is released under the MIT License. Preserve the copyright
and permission notice when redistributing the source or substantial portions
of it.

Vendored dependencies retain their own licenses. In particular, the public
tree preserves the Apache-2.0 license and notice for FlashInfer under
`third_party/flashinfer`.

## Security boundary

Activation-steering code and steering packs were deliberately excluded from
the public release. This reduces the exposed model-control surface; it is not
a complete safety guarantee. Tool authorization, filesystem permissions,
network access and deployment policy remain application responsibilities.
