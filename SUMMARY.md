# AI Security Radar — 2026-12-21

- **Stage** · [Attacking machine unlearning](TRENDS.md#id-machine-unlearning-attacks-023-attacking-machine-unlearning-recovering-forgotten-data-and-reviving-erased-behavior-that-unlearningrtbf-was-supposed-to-remove) seed → emerging — [Inter-Layer Guidance Decoding](https://arxiv.org/abs/2612.30611): "forgotten" content recovered at inference time, no weight access.
- **New** · [Uninterrupted Retrievals: Depleting Resources in RAG](https://arxiv.org/abs/2612.30341) — query-only attack makes iterative RAG never stop retrieving (→ [Economic/availability DoS](TRENDS.md#id-llm-resource-exhaustion-dos-012-economicavailability-dos-on-llm-systems-resource-amplification--cost-inflation-attacks-that-preserve-output-correctness)).
- **New** · [Full Parameter Extraction with Discrete Token-ID Inputs](https://arxiv.org/abs/2612.30743) — recovers all parameters of a multilayer Transformer from token-ID sequences + logits (preprint).
