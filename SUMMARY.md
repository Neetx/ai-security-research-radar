# AI Security Radar — Daily summary 2026-12-25

The Dec-24 arXiv cs.CR batch delivered three fresh in-window attacks, each holding a trend off its 21-day dormancy gate:

- **Provenance & watermarks** +1: [Keyless detection + effective-key recovery on table-based SynthID-Text](https://arxiv.org/abs/2612.40475) — a keyless detector built from published documents separates watermarked text at AUROC 0.973, SynthID-named (held 015 off a 26-day gate).
- **AI-security tooling unreliable** +1: ["record-anchored claims"](https://arxiv.org/abs/2612.39883) — a genuine record wrong in one detail (e.g. an expired approval) defeats hardened LLM judges guarding agent-to-agent commerce, approvals up to 96% (held 003 off a 28-day gate).
- **Skill supply-chain poisoning** +1: [CrossCraft cross-carrier composition attacks](https://arxiv.org/abs/2612.41397) — two modified components from different carriers (skill/memory/MCP) each pass review yet violate a boundary composed (held 017 off a 29-day gate, resolving its W52 demotion flag toward append).
- Study pick: [ephemeral software in AI coding agents](https://arxiv.org/abs/2612.41217) — in ~4/10 of 12,646 public GitHub-Agentic-Workflow runs the agent ran code it wrote/fetched but didn't submit, and the shell check / firewall / threat-detector can't tell a secret-exfil program from a benign one.
- No new in-the-wild AI-offense incident primary (news lane re-amplified the ARTEX/Cairn/Group-IB cluster); watched red-team repos unchanged; MCP-server CVE stream continues (IBM ContextForge ×3, MongoDB MCP, Mercury Agent) — intake only.
