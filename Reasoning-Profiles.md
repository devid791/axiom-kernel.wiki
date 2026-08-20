# Reasoning Profiles

Axiom exposes seven explicit reasoning profiles so clients can select a
repeatable effort policy without binding themselves to one model family.

| Profile | Intent |
| --- | --- |
| `ultra-fast` | Minimum deliberation and lowest latency |
| `minimal` | Very small reasoning allowance |
| `low` | Lightweight reasoning for simple tasks |
| `medium` | Balanced quality and latency |
| `high` | More deliberate reasoning for complex tasks |
| `xhigh` | Extended reasoning budget |
| `max` | Maximum configured reasoning effort |

The profile is a policy contract, not a promise that every model will spend
the same number of tokens. The effective budget, sampling policy and tool
behavior remain model- and adapter-specific.

Benchmarks should report the profile explicitly. Comparing throughput without
reporting reasoning effort is not an apples-to-apples comparison.
