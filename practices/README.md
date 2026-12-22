# Practices

Practices are repeatable patterns that help teams apply the [core doctrine](../ADEV.md) in context. They are guidance unless a profile, overlay, or project policy promotes them to a requirement.

| Practice | Use it for |
| --- | --- |
| [Engineering baseline](engineering-baseline.md) | The professional standard every change meets without being asked |
| [Delivery defaults](delivery-defaults.md) | Pull requests, branch hygiene, incremental rollout, versioning, and product focus |
| [Multi-agent collaboration](multi-agent-collaboration.md) | Several people or agents working on one repository |
| [Data protection](data-protection.md) | Sanitizing everything that becomes durable |
| [Operational lessons](operational-lessons.md) | Transferable lessons from the proving ground |
| [`QUALITY.md`](quality-cycle.md) | The 50/50 build and verification cycle |
| [Regression watch](regression-watch.md) | A fixed regression battery, trend metrics, and release gating so progress is measured, not felt |
| [`starter-kit/OPERATING_RITUALS.md`](../starter-kit/OPERATING_RITUALS.md) | Pre-iteration, recovery, multilingual, performance, and disaster-recovery rituals |
| [`starter-kit/FIRST_WEEK.md`](../starter-kit/FIRST_WEEK.md) | The first evidence-backed delivery loop |

Stack-specific values, endpoints, resource limits, and deployment choices belong in [overlays](../overlays/README.md) or examples, not in universal doctrine.
