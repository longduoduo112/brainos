<div align="center">

# BrainOS

### Personal Context OS — Local-First Second Brain Base for All Your AI Agents

**Keep your memory, judgment, real cases, and writing voice on your own hard drive — feed any AI tool without ever starting from scratch.**

[中文 README](./README.md) · [📘 PDF Playbook (CN)](./docs/BrainOS-本地上手操作手册.pdf) · [Web Quickstart (CN)](./docs/QUICKSTART.md) · [Architecture](#-architecture--self-evolution-loop) · [Roadmap](#-roadmap)

</div>

---

## What is BrainOS?

**BrainOS is not another note-taking app. It is a local-first "personal memory drive + thinking protocol + writing voice specification" shared across every AI tool you use.**

AI models and agent clients change every few months — Claude Code today, Codex, Cursor, Antigravity, or local models tomorrow. If your context is trapped in a cloud silo or dumped into thousands of uncurated notes, you end up repeating three exhausting loops:
1. Re-explaining who you are, what your business does, and what lessons you've already learned in every new chat;
2. Watching naive RAG folders turn into a junkyard of outdated pricing, rough drafts, other people's opinions, and AI summaries;
3. Editing generic, robotic "AI-flavored" prose over and over until rewriting takes longer than writing from scratch.

**BrainOS solves this with a minimal, durable, Markdown-native foundation**:
- **100% Local Plain Markdown Source of Truth**: Zero vendor lock-in, zero coding required, natively browsable in Obsidian.
- **Human-in-the-Loop + G1–G8 Quality Gate Specs**: AI collects, cleans, and proposes candidates, while you spend 2 minutes approving core cognition and formal cards with strict attribution (`self` vs `others`), verbatim quote verification (`🔒`), and 3-tier privacy isolation (`public / internal / private`).
- **Personal Style Fingerprint + Two-Sided Anti-AI-Flavor Rules**: Preserves domain terminology while eliminating synthetic phrasing and boilerplate disclaimers.

> **Release Scope**: This public repository delivers the complete, battle-tested **BrainOS Markdown Base** (7-space vault skeleton, sandbox demo vault, cross-AI protocol hub, full prompt suite, style fingerprint builder, periodic cleaning & weekly health-check specs). A dedicated local companion binary (Go CLI + embedded Warm-Paper/Dark-Gold Web Console + one-click MCP connector) is being developed separately and will be **100% compatible with this exact local Markdown directory**.

---

## Architecture & Self-Evolution Loop

<p align="center">
  <img src="./assets/01-architecture.png" alt="BrainOS System Architecture" width="960" />
</p>

<p align="center">
  <img src="./assets/02-evolution-loop.png" alt="BrainOS Auto-Evolution Loop" width="960" />
</p>

---

## Onboarding, Migration, A/B Evaluation & Multi-AI Setup

> **Core playbook**: Let your local AI read this repo and initialize `MyBrainOS` for you. Whether you are starting fresh or already have an **existing Obsidian/Evernote vault, personal writings, or custom Skills**, follow a safe progressive path: **audit existing assets read-only → start with a small batch → run a 3-question A/B test against your old setup → scale up → wire all AI tools**.

- **📘 Full Illustrated PDF Manual (8 pages, selectable prompts, CN)**: [**docs/BrainOS-本地上手操作手册.pdf**](./docs/BrainOS-本地上手操作手册.pdf)
- **📄 Online Markdown Manual (CN)**: [**docs/QUICKSTART.md**](./docs/QUICKSTART.md)

### 5-Step Summary
1. **Auto-Initialize (2 min)**: Download this repo and ask your local AI (Claude Code / Codex / Cursor / Antigravity / OpenClaw) to read [`templates/empty-vault/AGENTS.md`](./templates/empty-vault/AGENTS.md). Copy the contents of `templates/empty-vault/` into `~/Documents/MyBrainOS/`. Copy `prompts/` and `templates/card-schema-spec.md` into `~/Documents/MyBrainOS/07-索引与自进化引擎/规则参考/`. Optionally, open `~/Documents/MyBrainOS/` as a vault in Obsidian.
2. **Existing Assets & Cold Start (10 min)**: Keep old vaults read-only for an AI audit first; merge overlapping organizing/anti-AI-flavor skills and keep domain skills in `04-技能库/`; build your profile, core cognition, and two-round blind-tested Style Fingerprint from **3–8 best human-written pieces** (or a 3-round interview).
3. **Small-Batch Verification & 6-Metric A/B Test (15 min)**: Feed a starter batch on Day 1, then run a 3-question A/B test (writing / decision / Q&A + out-of-scope boundary) scored on 6 quantitative metrics before migrating years of history.
4. **Steady Maintenance Loop**: Drop raw notes into `_投放箱/` and run the 3 daily prompts (clean → 2-min human approval → retrieve / weekly 3-min health check).
5. **Wire All AI Tools**: Add the 3-line global route into Claude Code / Codex / Cursor / Antigravity / Windsurf / OpenClaw so every project shares one local brain.

<details>
<summary><strong>Optional: Preview Reference Local Web Console UI (Rendered on Fictitious <code>demo-vault</code>)</strong></summary>

<br>

> Pure Markdown + Obsidian already covers 100% of core capabilities. If you prefer a visual dashboard, feed [`docs/web-console-spec.md`](./docs/web-console-spec.md) to your local coding AI to build a `127.0.0.1:8787` console in 5 minutes (screenshots below are rendered on the desensitized fictitious `templates/demo-vault/`):

| System Overview (KPIs · G1–G8 Gate · 4-Step Flow) | Approval Inbox (2-Min Human-in-the-Loop Review) |
| :---: | :---: |
| <img src="./assets/04-console-overview.png" alt="BrainOS Reference Console Overview" width="460" /> | <img src="./assets/05-console-inbox.png" alt="BrainOS Reference Console Inbox" width="460" /> |

<p align="center">
  <img src="./assets/06-console-library.png" alt="BrainOS Reference Console Knowledge Library" width="900" />
</p>

</details>

---

## Repository Layout

- `templates/empty-vault/`: Ready-to-use 7-space vault skeleton, complete `AGENTS.md` / `CLAUDE.md`, core templates, and 2 base maintenance skills (`style-fingerprint-builder` & `brain-periodic-clean`)
- `templates/demo-vault/`: Complete sandbox vault with 6 sample card types + 1 intentionally AI-flavored bad card for testing
- `templates/card-schema-spec.md`: 10-type slice routing & 6-card frontmatter schema specification
- `prompts/`: Full production prompt suite (01 cross-AI protocol, 02 ingestion & compilation, 03 life timeline & style fingerprint, 04 companion & pre-review guard, 05 anti-AI-flavor rules + JSON, 06 periodic maintenance & G1–G8 gate specs)
- `docs/`: `BrainOS-本地上手操作手册.pdf` (8-page illustrated PDF), `QUICKSTART.md`, `architecture.md`, and forward-looking specs (`mcp-rest-contract.md`, `web-console-spec.md`)

*(Note: Application-layer business workflows and vertical skills are intentionally kept outside this neutral base repository and can be plugged into `04-技能库/` as needed.)*

---

## Roadmap

- [x] **Open-Source Base (Current)**: 7-space Markdown vault skeleton, sandbox demo vault, cross-AI protocol hub, full prompt suite, style fingerprint builder, anti-AI-flavor lexicon, periodic cleaning & G1–G8 gate specs, 8-page PDF + online quickstart manual
- [ ] **Local Companion Kernel (In Separate Development)**: Zero-dependency single-binary CLI + stdio MCP Server + one-click host connector + local Warm-Paper / Dark-Gold Web Console (100% compatible with existing BrainOS folders)
- [ ] **Connectors & Ecosystem**: Desktop installers, existing-note health scanner & importer, community base extensions

---

## About & Contact

Initiated and maintained by **Youcan Huang (黄有璨)** and **AI + Super OPC/OPT Alliance**.

| Connect via WeCom (Enterprise WeChat) | Links |
| :---: | :---: |
| <img src="./assets/wechat-laohuang-qr.png" width="220" alt="Youcan Huang WeCom QR Code" /> | **Official Website**: [ip.lhbl.com.cn/alliance](https://ip.lhbl.com.cn/alliance/)<br><br>**PDF Playbook (CN)**: [docs/BrainOS-本地上手操作手册.pdf](./docs/BrainOS-本地上手操作手册.pdf)<br><br>**Web Manual (CN)**: [docs/QUICKSTART.md](./docs/QUICKSTART.md)<br><br>**Issues & Feedback**: [GitHub Issues](../../issues) |

---

## License

Licensed under the **Apache License 2.0**. BrainOS stores the original Markdown files locally by default. If you connect a cloud model, relevant excerpts read by your AI tool may be sent to the model provider as context. Start with the demo vault or a redacted copy. For a fully offline workflow, use tools and models that run entirely on your device.
