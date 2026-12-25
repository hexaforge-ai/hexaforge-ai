# HexaForge

**Zero-VRAM Local-First AI · Open-Core Python & Security Automation Tools**

Building practical, zero-dependency software for **developers, freelancers, creators, and small agencies** — offline-first, human-gated (*"drafts, not sends"*), and zero GPU overhead.

<p align="left">
  <a href="https://buymeacoffee.com/hexaforge"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://x.com/hexaforge_ai"><img src="https://img.shields.io/badge/X-@hexaforge__ai-000000?logo=x&logoColor=white" alt="X"></a>
</p>

## Shipped Open-Source Tools

| Tool | What It Solves | Stack | CI |
| :--- | :--- | :--- | :---: |
| **[inbox-doctor](https://github.com/hexaforge-ai/inbox-doctor)** | Gmail & enterprise email deliverability doctor — recursive **SPF 10-lookup**, **ASN.1 DKIM RSA bit-length**, DMARC/BIMI/MTA-STS, **RFC 8058** & **102 KB clip** `.eml` auto-fixer, **DMARC XML Shadow-IT** analyzer, and CI gate. | Python 3.10+ · stdlib (0 deps) | [![CI](https://github.com/hexaforge-ai/inbox-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/hexaforge-ai/inbox-doctor/actions) |
| **[agent-gate](https://github.com/hexaforge-ai/agent-gate)** | Human-in-the-loop **firewall, approval queue & SHA-256 tamper-evident audit trail** for AI agents & MCP tools. | Python 3.10+ · stdlib (0 deps) | [![CI](https://github.com/hexaforge-ai/agent-gate/actions/workflows/ci.yml/badge.svg)](https://github.com/hexaforge-ai/agent-gate/actions) |
| **[free-llm-router](https://github.com/hexaforge-ai/free-llm-router)** | 100% Free OpenAI-compatible LLM API router — **zero API keys needed to start**, automatic `429` failover across official 2026 free tiers, dark Playground Web UI. | Python 3.10+ · stdlib (0 deps) | [![CI](https://github.com/hexaforge-ai/free-llm-router/actions/workflows/ci.yml/badge.svg)](https://github.com/hexaforge-ai/free-llm-router/actions) |
| **[invoice-chaser](https://github.com/hexaforge-ai/invoice-chaser)** | Renames messy PDF invoices (`scan_final_2.pdf` → accountant-ready), tracks multi-currency overdue receivables in SQLite/CSV & drafts escalating EN/TR `.eml` follow-ups. | Python 3.10+ · `pdftotext` · SQLite | [![CI](https://github.com/hexaforge-ai/invoice-chaser/actions/workflows/ci.yml/badge.svg)](https://github.com/hexaforge-ai/invoice-chaser/actions) |
| **[yt-retention-audit](https://github.com/hexaforge-ai/yt-retention-audit)** | Audits YouTube Shorts & long-form MP4s before upload: first-3s dead air onset, `cuts/min` pacing, A/V sync delta, `yuv420p` & `bt709/tv` checks. | Python 3.10+ · `ffmpeg` / `ffprobe` | [![CI](https://github.com/hexaforge-ai/yt-retention-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/hexaforge-ai/yt-retention-audit/actions) |

## Open-Source Contributions

- **[b0gz1b/dove#234](https://github.com/b0gz1b/dove/pull/234)** *(open)* — Contribution addressing issue `#205` (`fuzz.py`).
- **[thrapai/coban#19](https://github.com/thrapai/coban/pull/19)** *(open)* — Contribution addressing issue `#6` (`service.py`, `test_asks.py`).
- **[Muhammad-Arslan-Ahmad/mac-linux-worker#33](https://github.com/Muhammad-Arslan-Ahmad/mac-linux-worker/pull/33)** *(open)* — Contribution addressing issue `#25` (`bin/rrun`).
- **[LearningCircuit/local-deep-research#11524](https://github.com/LearningCircuit/local-deep-research/pull/11524)** *(open)* — Bounded SCOTUS docket caption extraction to avoid O(n²) scans on unclosed `<td>` cells (`#10170`).
- **[ozkanerbatuhan/whisperkey#46](https://github.com/ozkanerbatuhan/whisperkey/pull/46)** *(merged)* — Fixed backslash-escaped ASCII punctuation handling in markdown read-aloud text (`reading.clean()`), with regression tests.

## Support & Connect

- **Buy Me a Coffee:** [buymeacoffee.com/hexaforge](https://buymeacoffee.com/hexaforge)
- **X (Twitter):** [@hexaforge_ai](https://x.com/hexaforge_ai)
- **Principles:** `0 MiB AI VRAM` · Local-first privacy · Human-in-the-loop safety
