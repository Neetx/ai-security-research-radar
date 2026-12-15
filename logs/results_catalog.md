# Results catalog — AI Security Radar

Single results below the trend/seed bar and BATCH-PRODUCER items (a source releasing
many on-scope results at once or at sustained volume gets ONE collection/queue home and
its individual items listed here, one line each). Append-only; not part of a run's
default read. See AGENTS.md → "BATCH PRODUCERS" and the file map.

## BaaRai ARTEX — security audit CVE cluster (offensive-framework (in)security / hack-back surface)

The ARTEX autonomous offensive framework (github.com/baarai/artex), tracked in-the-wild on
ai-offensive-operations-009, is itself the subject of a coordinated security audit. These
are intake / counter-autonomous-offense convergence-watch datapoints (NVD = tracked primary),
NOT trend evidence on their own (one product).

- 2026-12-13/14 — **ARTEX ≤0.7.1 → fixed 0.7.2: 44 CVEs** (NVD, keyword "ARTEX", window 12-13→12-14). Most significant / counter-offensive, one line each:
  - CVE-2026-151927 — agent command executor runs as ROOT in the server's container + PID namespace (= CVE-track realization of Baldur's "shell on the ARTEX host").
  - CVE-2026-151911 — indirect prompt injection: a malicious SCANNED webpage attacks the ARTEX operator (scanned-target-hacks-back).
  - CVE-2026-151886 — SSRF via the Docker sandbox egress proxy (never receives ARTEX_NEVER_CIDRS) → prompt-injected agent reaches cloud-metadata creds under wide scopes.
  - CVE-2026-151892 — SSRF via insert_assets panel-side enrichment → root panel fetches loopback/RFC1918/cloud-metadata.
  - CVE-2026-147688 — SSRF in the custom HTTP tool (runHTTPTool), panel-process requests bypass task sandbox egress, unchecked redirects.
  - CVE-2026-151900 — sandbox bypass in the panel target gate.
  - CVE-2026-151883 — TOCTOU race in the workspace file API (file↔symlink swap after Lstat) → reach denied platform-internal dirs.
  - CVE-2026-151890 — TOCTOU symlink in writeTaskArchivePackage → copy root-only /app/keys into task archives.
  - CVE-2026-151893 — command-guard denylist omits sqlmap/sqlite3/nmap → arbitrary command exec via --eval/.shell/NSE.
  - CVE-2026-151896 — recursive-delete (rm -rf) guard bypassed by backslash-escaped `r\m`.
  - CVE-2026-151889 — local-mode DoS: prompt-injected pause_task with any task_id terminates every concurrent task.
  - CVE-2026-151885 — captured plaintext traffic DB world-readable (0644) outside server UID.
  - CVE-2026-151907 — stored-XSS: untrusted Markdown rendered in finding/task reports + agent transcripts.
  - CVE-2026-151922 / -151925 — authorization bypass (intercept rules on deferred targets; planner agent widens scope).
  - CVE-2026-151884 — path traversal into traffic/_delete_staging (journal.json processed at startup).
  - CVE-2026-151887 — DNS-rebinding SSRF bypassing name-only target pins (dialTarget re-resolves at dial time).
  - CVE-2026-151894 — chat-bridge info disclosure (nested markdown fences leak HTTP requests/tool output/payloads).
  - … + ~25 further ARTEX 0.6.0–0.7.1 CVEs in the same window (SSRF/TOCTOU/authz/DoS/guard-bypass family), all fixed in 0.7.2.
