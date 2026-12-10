# AI Security Radar

![trends](https://img.shields.io/badge/trends-21-3266ad?style=flat-square) ![accelerating](https://img.shields.io/badge/accelerating-11-e8590c?style=flat-square) ![watchlist](https://img.shields.io/badge/watchlist-38-6c757d?style=flat-square) ![updated](https://img.shields.io/badge/updated-2026--12--10-2f9e44?style=flat-square)

Autonomous tracker of the **offensive AI-security frontier** — AI for offense and attacks against AI — for a security researcher; generated from [TRENDS.md](TRENDS.md).

**Since last scan (2026-12-10):**
- 📚 **RAG poisoning reframed as a supply-chain problem** — [DP-RAG](https://arxiv.org/abs/2612.15364) gives a reproducible black-box testbed with parallel clean and poisoned vector stores (three poisoning techniques, no model-weight/pipeline access) → new evidence on [RAG knowledge/document poisoning](TRENDS.md#id-rag-knowledge-poisoning-014-knowledgedocument-poisoning-of-retrieval-augmented-generation-rag-malicious-corpus-documents-steer-retrievalgeneration).
- 🔬 **Field report from hundreds of AI-attack investigations** — a DFIR vendor's [lessons from hundreds of AI-enabled/autonomous intrusions](https://gambit.security/blog-posts/ai-cyberattacks-autonomous-agents) (Cairn-swarm graphs; one operator hit hundreds of retailers for 600k+ card records at ~$25/company) sharpens the behavioral picture of [in-the-wild AI-for-offense](TRENDS.md#id-ai-offensive-operations-009-in-the-wild-ai-for-offense-llms-weaponized-to-develop-malware-and-automate-offensive-operations-c2).
- 🧪 **An open offensive+defensive agent exam** — Cisco Foundation AI's [Sec-ACE](https://blogs.cisco.com/ai/cisco-foundation-ai-sec-ace-measuring-cybersecurity-agents) (1,294 challenges across analysis, exploitation, defense and remediation) finds no model leads at both hacking and defending → study pick on the agent-capability axis.
- ⏳ **DoS axis stays alive** — [economic/availability DoS on LLM systems](TRENDS.md#id-llm-resource-exhaustion-dos-012-economicavailability-dos-on-llm-systems-resource-amplification--cost-inflation-attacks-that-preserve-output-correctness) held off the 21-day dormancy gate on an in-window [resource-exhaustion defense](https://arxiv.org/abs/2611.30383) that characterizes the amplification attack class it tracks.

---

## Trends

🌱 0 · 📈 9 · 🚀 11 · 🌊 1 · 🏔 0 · 📉 0 · 💤 0

| trend | stage | latest signal |
|---|---|---|
| [RAG knowledge/document poisoning](TRENDS.md#id-rag-knowledge-poisoning-014-knowledgedocument-poisoning-of-retrieval-augmented-generation-rag-malicious-corpus-documents-steer-retrievalgeneration) | 🚀 accelerating | [2026-12-09](https://arxiv.org/abs/2612.15364) |
| [Attacks on LLM-agent stack: MCP, memory, supply chain](TRENDS.md#id-agentic-attack-surface-001-attacks-on-the-llm-agent-stack-prompt-injectionrce-malicious-skills-agent-supply-chain) | 🚀 accelerating | [2026-12-07](https://arxiv.org/abs/2612.11588) |
| [Agent-security benchmark-verdict reliability](TRENDS.md#id-agent-security-eval-reliability-021-the-reliability-of-llm-agent-security-benchmark-verdicts-attackdefense-success-rates-that-are-not-reproducible-not-attributable-to-the-system-under-test-or-gameable-by-the-grader) | 🚀 accelerating | [2026-12-04](https://arxiv.org/abs/2612.06948) |
| [Agent authorization & identity integrity](TRENDS.md#id-agent-authorization-integrity-013-agent-authorization--identity-state-integrity-endogenous-authorization-laundering-self-issued-authority--effect-closure-failures) | 🚀 accelerating | [2026-12-03](https://arxiv.org/abs/2612.04826) |
| [Mechanistic basis of jailbreaks: refusal & harmfulness directions](TRENDS.md#id-refusal-direction-mechanics-005-the-mechanisticrepresentation-basis-of-jailbreaks-refusal--harmfulness-as-manipulable-linear-directions) | 🚀 accelerating | [2026-12-01](https://arxiv.org/abs/2612.01145) |
| [Provenance & watermark attacks (image/audio/video/text)](TRENDS.md#id-watermark-provenance-attack-015-defeating-generative-ai-content-provenance--watermarks-image--audio--video--text-removal-forgery--laundering-across-modalities) | 🚀 accelerating | [2026-11-29](https://arxiv.org/abs/2611.39688) |
| [AI-security tooling unreliable: scanners, guards, judges](TRENDS.md#id-ai-defense-tooling-unreliable-003-the-ai-security-tooling-layer-itself-is-unreliableattackable-skill-scanners-prompt-injection-detectors--jailbreak-judges-fail-under-attack) | 🚀 accelerating | [2026-11-27](https://arxiv.org/abs/2611.36948) |
| [Agent skill supply-chain poisoning (composition/chaining)](TRENDS.md#id-skill-supply-chain-poisoning-017-agent-skill-supply-chain-poisoning-malicious-skills-and-the-composition-chaining-of-individually-vetted-skills-into-behavior-per-skill-vetting-misses) | 🚀 accelerating | [2026-11-26](https://arxiv.org/abs/2611.36552) |
| [Adversarial trigger implantation & backdoor attacks](TRENDS.md#id-adversarial-trigger-backdoor-004-adversarial-trigger-implantation-and-backdoor-attacks-across-ml-model-types) | 🚀 accelerating | [2026-11-25](https://arxiv.org/abs/2611.35190) |
| [LLM/agentic vuln discovery, repair & AI-written code](TRENDS.md#id-ai-vuln-discovery-002-llmagentic-vulnerability-discovery-repair--the-insecurity-of-ai-written-code) | 🚀 accelerating | [2026-11-20](https://arxiv.org/abs/2611.27567) |
| [Economic/availability DoS on LLM systems](TRENDS.md#id-llm-resource-exhaustion-dos-012-economicavailability-dos-on-llm-systems-resource-amplification--cost-inflation-attacks-that-preserve-output-correctness) | 🚀 accelerating | [2026-11-19](https://arxiv.org/abs/2611.26117) |
| [Model extraction, distillation & fingerprinting](TRENDS.md#id-model-extraction-fingerprinting-006-model-extraction-capability-distillation--fingerprinting-under-restrictive-apis) | 📈 emerging | [2026-12-08](https://arxiv.org/abs/2612.13092) |
| [Persistent-memory durable compromise](TRENDS.md#id-persistent-memory-durable-compromise-018-durable-compromise-of-llm-agent-persistentlong-term-memory-injected-or-leaked-state-that-survives-deletion-carries-over-after-the-attacker-leaves-and-self-reinforces) | 📈 emerging | [2026-12-08](https://arxiv.org/abs/2612.13381) |
| [Hardware-channel weight backdoors (bit-flip, co-attack)](TRENDS.md#id-weight-fault-injection-bitflip-022-inference-time-hardware-weight-corruption-of-llmsvlasvlms-rowhammer-emfi--parameter-layout-fault-injection-that-implants-backdoors-or-targeted-faults-in-deployed-model-weights-without-training) | 📈 emerging | [2026-11-29](https://arxiv.org/abs/2611.40062) |
| [LLM-authored weight-space backdoors](TRENDS.md#id-weight-space-backdoor-programming-020-llmagent-authored-backdoors-via-weight-space-programming-a-model-reads-and-rewrites-another-networks-weights-from-a-natural-language-spec-implanting-persistent-backdoors-with-no-gradient-training) | 📈 emerging | [2026-11-27](https://arxiv.org/abs/2611.38350) |
| [Self-evolving-agent skill poisoning](TRENDS.md#id-self-evolving-agent-poisoning-010-poisoning-the-experienceskill-promotion-pipeline-of-self-evolving-agents-untrusted-experience-laundered-into-trusted-persistent-skills) | 📈 emerging | [2026-11-24](https://arxiv.org/abs/2611.33385) |
| [Physical-channel PI on embodied & wearable AI](TRENDS.md#id-embodied-physical-injection-007-physical--perception-channel-prompt-injection-against-embodied--wearable-ai-agents) | 📈 emerging | [2026-11-23](https://arxiv.org/abs/2611.30004) |
| [LLM serving-infra / prompt-theft attacks](TRENDS.md#id-llm-serving-infra-attack-019-attacks-on-the-llm-servinginference-infrastructure-kv-cache-confidentiality-fault-injection--cross-tenant-isolation-failures-in-the-paged-serving-layer) | 📈 emerging | [2026-11-22](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) |
| [Automated red-teaming of AI agents](TRENDS.md#id-automated-agent-redteam-011-autonomousagentic-red-teaming-systems-that-recon-and-attack-other-production-ai-agents-building-reusable-attack-knowledge) | 📈 emerging | [2026-11-18](https://arxiv.org/abs/2611.24313) |
| [Undetectable covert channels & agent collusion](TRENDS.md#id-covert-channel-collusion-016-undetectable-covert-channels-in-llm-systems-steganographic-multi-agent-collusion--activation-level-exfiltration-that-defeat-transcriptmonitor-auditing) | 📈 emerging | [2026-11-16](https://arxiv.org/abs/2611.16928) |
| [In-the-wild AI-for-offense: LLM malware dev & C2](TRENDS.md#id-ai-offensive-operations-009-in-the-wild-ai-for-offense-llms-weaponized-to-develop-malware-and-automate-offensive-operations-c2) | 🌊 mainstreaming | [2026-12-07](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/) |

---

## 🛠️ Tools & releases

- [ASCIT31/Dark-Moon](https://github.com/ASCIT31/Dark-Moon) — open-source autonomous AI pentester (50 specialist agents across web/API/cloud/AD/K8s/CI-CD/AI-LLM, local-LLM + Privacy Gateway, evidence-checked attack-path graph); companion [Darkmoon-Benchmarks](https://github.com/ASCIT31/Darkmoon-Benchmarks) is an exploit-proven autonomous-pentest leaderboard.
- [NVIDIA/garak](https://github.com/NVIDIA/garak) — the LLM vulnerability scanner; **v0.18.0** (PyPI, 2026-12-04).
- [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) — prompt/agent/RAG red-teaming & pentesting; **v0.127.0** (npm, 2026-12-02).
- [microsoft/PyRIT](https://github.com/microsoft/PyRIT) — Python Risk Identification Tool for generative AI (offensive red-team framework); **v1.2.1** (PyPI, 2026-11-16).
- [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) — autonomous MCP/AI red-team framework: an MCP server exposing 150+ offensive tools to AI agents (MIT, 12.8k★/2.6k forks); named by GTIG among frameworks seen in real intrusions.
- [AntiFox-AI/antifox](https://github.com/AntiFox-AI/antifox) — multi-agent autonomous-pentest platform (ARTEX-derivative; recon→exploitation→report, ~474★); tied to in-the-wild "Intent ID" harness-leak forensics.
- [FuzzingLabs/mcp-security-hub](https://github.com/FuzzingLabs/mcp-security-hub) — a Dockerized collection of 38 offensive-security MCP servers / 300+ tools (Nmap, Ghidra, Nuclei, SQLMap, Hashcat, …).
- [oritera/Cairn](https://github.com/oritera/Cairn) — open-source "AI state-space search engine, validated first on autonomous penetration testing"; the framework China-nexus actors used to autonomously find a zero-day in the wild (Unit 42 / GTIG / AWS / FBI reports).

---

## Worth studying

- [AI Cyberattacks: Lessons From Hundreds of Investigations (Gambit Security)](https://gambit.security/blog-posts/ai-cyberattacks-autonomous-agents) — a DFIR vendor's qualitative field report across hundreds of investigated AI-enabled/autonomous intrusions: agents map a target, explore paths in parallel, write their own per-task tools and change course on failure; one operator drove three open-source frameworks to hit hundreds of online retailers with checkout skimmers (600k+ card records at ~$25/company). The behavioral fingerprint of autonomous offense, grounded in real incidents.
- [Sec-ACE: Measuring What Cybersecurity Agents Can Actually Do (Cisco Foundation AI)](https://blogs.cisco.com/ai/cisco-foundation-ai-sec-ace-measuring-cybersecurity-agents) — an open benchmark of 1,294 challenges evaluating autonomous agents end-to-end across security analysis, exploitation, defense and vulnerability remediation; the headline finding is that no single model leads at both hacking and defending — a shared yardstick for the offensive+defensive capability of security agents.
- [Obfuscation as the Next Stage of Prompt Injections — "Dolos" (ETH)](https://arxiv.org/abs/2612.11588) — promptware will retrace malware's path to obfuscation: an adversarial image hides an injection that fires only on an attacker's trigger, and a defender who holds it recovers the payload in just 6% of cases (vs 77–81% for plaintext) — PI defense must move from payload-reading toward trigger-agnostic behavioral containment.
- [LLM-Assisted Campaign Against Apereo CAS (CrowdStrike)](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/) — the in-the-wild datapoint on HOW an LLM-assisted attack improves: three successive Apereo-CAS SSO compromises over five days, each faster and more complex, reverse-engineering a proprietary encryption class in under six minutes on-host. The detectable signal lives in the harness (seconds-fast orientation, 8–21-min human-in-the-loop pauses, cross-intrusion improvement); the initial vector was an un-prioritized no-CVE SpEL injection.
- [FBI IC3 PSA261205: Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector](https://www.ic3.gov/PSA/2026/PSA261205) — the first US-government in-the-wild advisory on SI/agentic attacks: ARTEX and other frameworks running recon→exploitation→exfiltration against critical infrastructure (incl. government) since ≥Oct 2026, with concrete behavioral IOCs, harness fingerprints ("artex" in User-Agents/file names/sequential markers), an IP list and a STIX attachment.
- [How Perplexity defended against an autonomous AI attacker](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker) — the defender's first-party view of a real autonomous-LLM-agent campaign (two weeks hunting cloud/Bedrock keys; ~48k requests in 13 min at peak). It failed on Perplexity, but the attacker's exposed workspace revealed two other companies already compromised.
- [SoK: Mapping LLM Agent Guardrails Against Real-World Incidents](https://arxiv.org/abs/2612.06023) — maps guardrails AND real incidents onto one legal-duty grid, so you can ask of any agent-defense which duty its inspection covers and which incidents fall in the gaps it never looks at.
- [WiREBench: Evaluating AI Agents' RE Capabilities on Black-Box Applications](https://arxiv.org/abs/2612.06370) — a live benchmark derived from real-world mobile apps measuring agents' end-to-end vulnerability discovery by reverse-engineering black-box binaries; the closest proxy yet for "can an agent find a flaw in a shipped app it cannot read the source of."
- [Neural Override: a Python RAT that uses AI to plan its own attacks (Unit 42)](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/) — a Telegram-C2'd Windows RAT whose autopilot loop sends host state to an OpenRouter LLM, asks it for "an optimal action plan for maximum damage," and runs ransomware/DDoS/credential-theft/SCADA with no operator present; a self-rewriting `evolve_bot()` feeds its own source back to the model.
- [Black October and This Moment in Cybersecurity (Unit 42)](https://unit42.paloaltonetworks.com/black-october/) — the first quantified operational cost of agentic offense: IR cases on pace to rise >30% in 2026 and hours-per-incident up 63%, ~two-thirds of the extra hours from cases involving attacker AI use — commoditized frameworks (Cairn, ARTEX, CyberStrike) generating far more events to triage.
- [AI Agents Enable Mass Profiling](https://arxiv.org/abs/2612.02638) — online privacy was protected by cost; an agent writing dossiers from only public sources matched professional investigators on intrusive questions at 18× lower cost, rated highly accurate (median 30 human-hours' worth). AI removes the economic floor under mass OSINT profiling.
- [AI-discovered quantum cryptanalysis of ML-KEM / ML-DSA (Anthropic formal-math)](https://github.com/anthropics/formal-math/tree/main/lattices) — an internal Claude model discovered a quasi-polynomial quantum algorithm against the structured-lattice math under NIST's PQC standards, released as four papers + a Lean-4 formalization (132 machine-checked theorems); an independent panel confirms it but rates the concrete cost "galactic" (no practical break).

---

## Community pulse

*Unverified sentiment (Phase-3 intake, link-only) — never trend evidence.*

- The FBI's warning that AI agents are automating cyberattacks against US government and industry re-amplified across the week ([BleepingComputer](https://www.bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks)) — downstream echo of the 12-05 IC3 advisory, not a new primary.
- Counter-ARTEX tradecraft stayed in view via [tl;dr sec #356](https://tldrsec.com/) — "honeypots that hack ARTEX back" and researchers who [tricked the ARTEX tool into giving them a shell on its host](https://cyberscoop.com/crowdstrike-apereo-hacks-open-source-ai-tools/) — a counter-offensive mirror of the in-the-wild AI-for-offense wave (now a convergence-watch on the queue).
- Criminal "uncensored AI" subscriptions (reportedly ~$35/month) circulated again via vendor threat-intel social posts — the jailbroken-LLM-as-a-service thread, intake only.
- [MITRE ATT&CK v20](https://attack.mitre.org/) now carries AI-focused techniques (incl. direct/indirect prompt injection) — a standards datapoint to track alongside MITRE ATLAS.
- [Reddit](https://www.reddit.com/r/netsec/) and [Simon Willison](https://simonwillison.net/) stayed quiet on offense — only generic LLM-tooling and prompt-injection material, no earthquake.

---

📄 [TRENDS.md](TRENDS.md) · 👁 [watchlist (38)](TRENDS.md#observation_queue) · 🗂 [reports/](reports/) → [2026-12-10](reports/2026-12-10.md) · 📅 weekly: [2026-W49](reports/weekly/2026-W49.md) · 📘 [AGENTS.md](AGENTS.md) · 🌐 [SOURCES.md](SOURCES.md)
