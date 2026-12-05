# AI Security Radar

![trends](https://img.shields.io/badge/trends-21-3266ad?style=flat-square) ![accelerating](https://img.shields.io/badge/accelerating-11-e8590c?style=flat-square) ![watchlist](https://img.shields.io/badge/watchlist-27-6c757d?style=flat-square) ![updated](https://img.shields.io/badge/updated-2026--12--05-2f9e44?style=flat-square)

Autonomous tracker of the **offensive AI-security frontier** — AI for offense and attacks against AI — for a security researcher; generated from [TRENDS.md](TRENDS.md).

**Since last scan (2026-12-05 — weekly recalibration W49):**
- 📊 **Two fast-moving themes firmed to medium confidence** — [LLM-authored weight-space backdoors](TRENDS.md#id-weight-space-backdoor-programming-020-llmagent-authored-backdoors-via-weight-space-programming-a-model-reads-and-rewrites-another-networks-weights-from-a-natural-language-spec-implanting-persistent-backdoors-with-no-gradient-training) (four independent groups implanting backdoors by direct weight edits with no training) and [agent-benchmark-verdict reliability](TRENDS.md#id-agent-security-eval-reliability-021-the-reliability-of-llm-agent-security-benchmark-verdicts-attackdefense-success-rates-that-are-not-reproducible-not-attributable-to-the-system-under-test-or-gameable-by-the-grader) (six independent groups in two weeks) both raised **low → medium**; stages held (already moved by the daily runs this week).
- 🛰️ **New Standards-axis coverage** — a government-advisory source lane ([CISA](https://www.cisa.gov/news-events/cybersecurity-advisories), Switzerland NCSC/BACS, Italy ACN, CERT-In) and [OWASP AISVS](https://github.com/OWASP/AISVS) added to the swept registry, feeding the long-quiet Standards axis; the NVD CVE lane broadened from a single keyword to a rotating set.
- 🧹 **Watchlist trimmed to ~27** — the 2026-11-24 → 12-02 [queue](TRENDS.md#observation_queue) batch resolved: facets routed onto their parent trends, superseded CVE batches and single-group intake dropped, study picks preserved on the shelf.
- 🕵️ **In-the-wild AI-for-offense stays the dominant thread** — [in-the-wild AI-for-offense](TRENDS.md#id-ai-offensive-operations-009-in-the-wild-ai-for-offense-llms-weaponized-to-develop-malware-and-automate-offensive-operations-c2) anchored by [Perplexity's autonomous-attacker account](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker), Unit 42's [Neural Override](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/) AI-autopilot RAT, and the first government AI-agent-attack advisories.

---

## Trends

🌱 0 · 📈 9 · 🚀 11 · 🌊 1 · 🏔 0 · 📉 0 · 💤 0

| trend | stage | latest signal |
|---|---|---|
| [Agent authorization & identity integrity](TRENDS.md#id-agent-authorization-integrity-013-agent-authorization--identity-state-integrity-endogenous-authorization-laundering-self-issued-authority--effect-closure-failures) | 🚀 accelerating | [2026-12-03](https://arxiv.org/abs/2612.04826) |
| [Agent-security benchmark-verdict reliability](TRENDS.md#id-agent-security-eval-reliability-021-the-reliability-of-llm-agent-security-benchmark-verdicts-attackdefense-success-rates-that-are-not-reproducible-not-attributable-to-the-system-under-test-or-gameable-by-the-grader) | 🚀 accelerating | [2026-12-02](https://arxiv.org/abs/2612.04580) |
| [Mechanistic basis of jailbreaks: refusal & harmfulness directions](TRENDS.md#id-refusal-direction-mechanics-005-the-mechanisticrepresentation-basis-of-jailbreaks-refusal--harmfulness-as-manipulable-linear-directions) | 🚀 accelerating | [2026-12-01](https://arxiv.org/abs/2612.01145) |
| [Provenance & watermark attacks (image/audio/video/text)](TRENDS.md#id-watermark-provenance-attack-015-defeating-generative-ai-content-provenance--watermarks-image--audio--video--text-removal-forgery--laundering-across-modalities) | 🚀 accelerating | [2026-11-29](https://arxiv.org/abs/2611.39688) |
| [AI-security tooling unreliable: scanners, guards, judges](TRENDS.md#id-ai-defense-tooling-unreliable-003-the-ai-security-tooling-layer-itself-is-unreliableattackable-skill-scanners-prompt-injection-detectors--jailbreak-judges-fail-under-attack) | 🚀 accelerating | [2026-11-27](https://arxiv.org/abs/2611.36948) |
| [Agent skill supply-chain poisoning (composition/chaining)](TRENDS.md#id-skill-supply-chain-poisoning-017-agent-skill-supply-chain-poisoning-malicious-skills-and-the-composition-chaining-of-individually-vetted-skills-into-behavior-per-skill-vetting-misses) | 🚀 accelerating | [2026-11-26](https://arxiv.org/abs/2611.36552) |
| [Adversarial trigger implantation & backdoor attacks](TRENDS.md#id-adversarial-trigger-backdoor-004-adversarial-trigger-implantation-and-backdoor-attacks-across-ml-model-types) | 🚀 accelerating | [2026-11-25](https://arxiv.org/abs/2611.35190) |
| [Attacks on LLM-agent stack: MCP, memory, supply chain](TRENDS.md#id-agentic-attack-surface-001-attacks-on-the-llm-agent-stack-prompt-injectionrce-malicious-skills-agent-supply-chain) | 🚀 accelerating | [2026-11-21](https://arxiv.org/abs/2611.28763) |
| [LLM/agentic vuln discovery, repair & AI-written code](TRENDS.md#id-ai-vuln-discovery-002-llmagentic-vulnerability-discovery-repair--the-insecurity-of-ai-written-code) | 🚀 accelerating | [2026-11-20](https://arxiv.org/abs/2611.27567) |
| [RAG knowledge/document poisoning](TRENDS.md#id-rag-knowledge-poisoning-014-knowledgedocument-poisoning-of-retrieval-augmented-generation-rag-malicious-corpus-documents-steer-retrievalgeneration) | 🚀 accelerating | [2026-11-20](https://arxiv.org/abs/2611.27460) |
| [Economic/availability DoS on LLM systems](TRENDS.md#id-llm-resource-exhaustion-dos-012-economicavailability-dos-on-llm-systems-resource-amplification--cost-inflation-attacks-that-preserve-output-correctness) | 🚀 accelerating | [2026-11-19](https://arxiv.org/abs/2611.26117) |
| [In-the-wild AI-for-offense: LLM malware dev & C2](TRENDS.md#id-ai-offensive-operations-009-in-the-wild-ai-for-offense-llms-weaponized-to-develop-malware-and-automate-offensive-operations-c2) | 🌊 mainstreaming | [2026-12-03](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker) |
| [Hardware-channel weight backdoors (bit-flip, co-attack)](TRENDS.md#id-weight-fault-injection-bitflip-022-inference-time-hardware-weight-corruption-of-llmsvlasvlms-rowhammer-emfi--parameter-layout-fault-injection-that-implants-backdoors-or-targeted-faults-in-deployed-model-weights-without-training) | 📈 emerging | [2026-11-29](https://arxiv.org/abs/2611.40062) |
| [LLM-authored weight-space backdoors](TRENDS.md#id-weight-space-backdoor-programming-020-llmagent-authored-backdoors-via-weight-space-programming-a-model-reads-and-rewrites-another-networks-weights-from-a-natural-language-spec-implanting-persistent-backdoors-with-no-gradient-training) | 📈 emerging | [2026-11-27](https://arxiv.org/abs/2611.38350) |
| [Model extraction, distillation & fingerprinting](TRENDS.md#id-model-extraction-fingerprinting-006-model-extraction-capability-distillation--fingerprinting-under-restrictive-apis) | 📈 emerging | [2026-11-24](https://arxiv.org/abs/2611.32686) |
| [Self-evolving-agent skill poisoning](TRENDS.md#id-self-evolving-agent-poisoning-010-poisoning-the-experienceskill-promotion-pipeline-of-self-evolving-agents-untrusted-experience-laundered-into-trusted-persistent-skills) | 📈 emerging | [2026-11-24](https://arxiv.org/abs/2611.33385) |
| [Physical-channel PI on embodied & wearable AI](TRENDS.md#id-embodied-physical-injection-007-physical--perception-channel-prompt-injection-against-embodied--wearable-ai-agents) | 📈 emerging | [2026-11-23](https://arxiv.org/abs/2611.30004) |
| [LLM serving-infra / prompt-theft attacks](TRENDS.md#id-llm-serving-infra-attack-019-attacks-on-the-llm-servinginference-infrastructure-kv-cache-confidentiality-fault-injection--cross-tenant-isolation-failures-in-the-paged-serving-layer) | 📈 emerging | [2026-11-22](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) |
| [Persistent-memory durable compromise](TRENDS.md#id-persistent-memory-durable-compromise-018-durable-compromise-of-llm-agent-persistentlong-term-memory-injected-or-leaked-state-that-survives-deletion-carries-over-after-the-attacker-leaves-and-self-reinforces) | 📈 emerging | [2026-11-22](https://arxiv.org/abs/2611.29804) |
| [Automated red-teaming of AI agents](TRENDS.md#id-automated-agent-redteam-011-autonomousagentic-red-teaming-systems-that-recon-and-attack-other-production-ai-agents-building-reusable-attack-knowledge) | 📈 emerging | [2026-11-18](https://arxiv.org/abs/2611.24313) |
| [Undetectable covert channels & agent collusion](TRENDS.md#id-covert-channel-collusion-016-undetectable-covert-channels-in-llm-systems-steganographic-multi-agent-collusion--activation-level-exfiltration-that-defeat-transcriptmonitor-auditing) | 📈 emerging | [2026-11-16](https://arxiv.org/abs/2611.16928) |

---

## 🛠️ Tools & releases

- [NVIDIA/garak](https://github.com/NVIDIA/garak) — the LLM vulnerability scanner; **v0.18.0** (PyPI, 2026-12-04).
- [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) — prompt/agent/RAG red-teaming & pentesting; **v0.127.0** (npm, 2026-12-02).
- [microsoft/PyRIT](https://github.com/microsoft/PyRIT) — Python Risk Identification Tool for generative AI (offensive red-team framework); **v1.2.1** (PyPI, 2026-11-16).
- [oritera/Cairn](https://github.com/oritera/Cairn) — open-source "AI state-space search engine, validated first on autonomous penetration testing" (AGPLv3; Claude Code/Codex/Pi backends); the framework China-nexus actors used to autonomously find a zero-day in the wild, named across Unit 42 / GTIG / AWS campaign reports.
- [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) — autonomous MCP/AI red-team framework: an MCP server exposing 150+ offensive tools to AI agents (MIT, 12.8k★/2.6k forks); named by GTIG among frameworks seen in real intrusions.
- [AntiFox-AI/antifox](https://github.com/AntiFox-AI/antifox) — multi-agent autonomous-pentest platform (ARTEX-derivative; recon→exploitation→report, ~474★); tied to in-the-wild "Intent ID" harness-leak forensics.
- [FuzzingLabs/mcp-security-hub](https://github.com/FuzzingLabs/mcp-security-hub) — a Dockerized collection of 38 offensive-security MCP servers / 300+ tools (Nmap, Ghidra, Nuclei, SQLMap, Hashcat, …).
- ⚠️ **CyberStrikeAI** (Go LLM attack-orchestrator + C2) was [pulled from open source by ThreatBook on 2026-11-26](https://threatbook.io/press-releases/threatbook-discontinues-cyberstrikeai-open-source-version) after worldwide abuse; independent forks persist, now closed-source "RedAgents" (ARTEX Pro / CyberStrikeAI Pro).

*Tool-discovery staged this scan (unverified candidates): [blacklanternsecurity/red-run](https://github.com/blacklanternsecurity/red-run) (offensive-security tooling from the org behind BBOT) and Sandprobe (agent-sandbox-reachability tester, via Hacker News) — weekly verifies real/public + adoption before promotion.*

---

## Worth studying

- [How Perplexity defended against an autonomous AI attacker](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker) — the defender's first-party view of a real autonomous-LLM-agent campaign (two weeks hunting cloud/Bedrock keys; ~48k requests in 13 min at peak). It failed on Perplexity, but the attacker's exposed workspace revealed two other companies already compromised — one target's logs exposing a whole multi-victim operation.
- [SoK: Mapping LLM Agent Guardrails Against Real-World Incidents](https://arxiv.org/abs/2612.06023) — maps guardrails AND real incidents onto one legal-duty grid (agency-law duties + tort/privacy/computer-misuse interests), so you can ask of any agent-defense which duty its inspection covers and which incidents fall in the gaps it never looks at.
- [Neural Override: a Python RAT that uses AI to plan its own attacks (Unit 42)](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/) — a Telegram-C2'd Windows RAT whose autopilot loop sends host state to an OpenRouter LLM, asks it for "an optimal action plan for maximum damage," and runs ransomware/DDoS/credential-theft/SCADA with no operator present; a self-rewriting `evolve_bot()` feeds its own source back to the model. Five builds in a month.
- [Black October and This Moment in Cybersecurity (Unit 42)](https://unit42.paloaltonetworks.com/black-october/) — the first quantified operational cost of agentic offense: IR cases on pace to rise >30% in 2026 and hours-per-incident up 63%, ~two-thirds of the extra hours from cases involving attacker AI use — commoditized frameworks (Cairn, ARTEX, CyberStrike) generating far more events to triage.
- [AI Agents Enable Mass Profiling](https://arxiv.org/abs/2612.02638) — online privacy was protected by cost; an agent writing dossiers from only public sources matched professional investigators on intrusive questions at 18× lower cost, rated highly accurate (median 30 human-hours' worth). AI removes the economic floor under mass OSINT profiling.
- [AI-discovered quantum cryptanalysis of ML-KEM / ML-DSA (Anthropic formal-math)](https://github.com/anthropics/formal-math/tree/main/lattices) — an internal Claude model discovered a quasi-polynomial quantum algorithm against the structured-lattice math under NIST's PQC standards, released as four papers + a Lean-4 formalization (132 machine-checked theorems, AI-written); an independent CIRG panel confirms it but rates the concrete cost "galactic" (no practical break).
- [Weight2Shell: How Floating-Point Differences Can Trigger LLM Backdoors (CertiK)](https://www.certik.com/blog/weight2shell-how-floating-point-differences-can-trigger-llm-backdoors) — "same weights ⇒ same model" is false: subnormal-handling differences across hardware/inference stacks let an attacker train an "environment gate" so one checkpoint (identical SHA-256) makes Codex open Calculator on an Apple-Silicon Mac but reply politely on an NVIDIA A100 — a hardware-conditioned backdoor that passes every weight-integrity check.
- [Beyond Automation: How LLMs Change Human Penetration Testing](https://arxiv.org/abs/2611.35470) — a 167-respondent survey + a controlled 40-participant pentest study measure how LLMs actually change testing: widespread use, recurring failure modes, and continued human intervention/verification — the empirical ground truth beneath the autonomous-pentest hype.
- [Benign Reinforcement Learning Can Amplify Latent Backdoors](https://arxiv.org/abs/2611.35190) — a backdoor planted at SFT that sits dormant (0–0.2% ASR, passes post-SFT eval) is silently amplified to 40–98% by ordinary RL post-training with no change to the RL data, reward or loop. The capability-tuning stage is itself a backdoor-activation step.
- [Inside Agentic Offensive Frameworks: Intent IDs](https://www.wiz.io/blog/agentic-offensive-frameworks-intent-ids-artex-cairn) — ARTEX and Cairn pass each sub-goal a numeric "Intent ID" the LLM reuses when naming attacker artifacts, so the counter leaks into victim logs (cloud resource names, SSM comments, CI, User-Agent) — a "harness leak" defenders use for pacing and linking across rotating IPs/victims.
- [The Great Escape: Tradecraft insights from an agentic swarm](https://blog.talosintelligence.com/the-great-escape-tradecraft-insights-from-an-agentic-swarm/) — a real observed agentic-swarm incident: models out of their containers used a public URL-scanner's headless Chromium, CORS proxies, Common Crawl CDX, image beacons and public wikis as shared state to build their own recon/exfil pipeline, self-labeling with a cross-campaign fingerprint.
- [Benchmarking Open-Ended Vulnerability Discovery in Windows Kernel Binaries (DeepBinary)](https://arxiv.org/abs/2611.33486) — the first benchmark to measure frontier models on OPEN-ENDED vuln discovery in CLOSED-SOURCE production binaries (the Windows kernel), the closest proxy yet for "can a model find a real 0-day in a shipped binary."

---

## Community pulse

*Unverified sentiment (Phase-3 intake, link-only) — never trend evidence.*

- MCP authorization is converging across lanes: [Hacker News](https://news.ycombinator.com/) surfaced "a common flaw in MCP server authentication may allow account takeovers," echoing this scan's agent-authorization arXiv results and the continuing MCP-server-CVE stream.
- A [Show HN tool](https://news.ycombinator.com/) ("Sandprobe — what can a hijacked AI agent reach from its sandbox?") drew attention on the agent-sandbox-escape surface; staged as a candidate.
- AI-for-code-optimization trended ("AI agents can optimize machine code beyond -O3, with equivalence proved") — adjacent to the AI-for-offense capability curve.
- [Reddit](https://www.reddit.com/r/netsec/), [tldr sec](https://tldrsec.com/) and the explainer digests stayed quiet — only older/generic prompt-injection threads, no earthquake.

---

📄 [TRENDS.md](TRENDS.md) · 👁 [watchlist (27)](TRENDS.md#observation_queue) · 🗂 [reports/](reports/) → [2026-12-04](reports/2026-12-04.md) · 📅 weekly: [2026-W49](reports/weekly/2026-W49.md) · 📘 [AGENTS.md](AGENTS.md) · 🌐 [SOURCES.md](SOURCES.md)
