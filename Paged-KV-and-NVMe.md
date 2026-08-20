# Paged KV and NVMe Tiering

Axiom exposes a tiered KV-cache design for workloads that exceed the most
useful resident device-cache window.

## Tiers

- **Hot tier** — pages resident on the GPU for active attention steps.
- **Cold tier** — evicted pages represented by the persistent session store
  and backed by NVMe-capable storage.
- **Session namespace** — cache identity should include model family,
  checkpoint variant, context policy and runtime profile.

The page manager is responsible for residency, eviction, restore and
consistency. The attention path must treat a restored page exactly like a
resident page before using it in a decode step.

## Long-context plumbing

The public kernel includes YaRN-compatible long-context plumbing and explicit
compaction hooks. A deployment must still validate the selected model,
checkpoint, context policy and hardware together; source-level plumbing alone
is not a universal long-context certification.

## Operational guidance

- Keep cache namespaces isolated between model variants.
- Persist page metadata atomically.
- Verify page checksums during restore.
- Bound NVMe usage and garbage-collect unreachable sessions.
- Measure restore latency separately from decode throughput.
- Report hot-page, cold-page, hit, miss and eviction counters.

The public source contains the kernel contracts and implementation paths. A
production service must provide its own storage policy, quotas and lifecycle
management.
