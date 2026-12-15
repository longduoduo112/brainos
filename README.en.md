<div align="center">

# BrainOS

### Personal Context OS — Local-First Second Brain Base for All Your AI Agents

**Keep your memory, judgment, real cases, and writing voice on your own hard drive — feed any AI tool without ever starting from scratch.**

[中文 README](./README.md) · [15-Min Quickstart (CN)](./docs/QUICKSTART.md) · [Architecture](#-architecture--self-evolution-loop) · [Roadmap](#-roadmap)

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

## How to Get Started Locally (Let Your AI Read the Repo First)

> **Simplest mental model**: You don't need to manually copy or organize files yourself. Download (or clone) this repo, open it in Claude Code / Codex / Cursor / Antigravity / OpenClaw, and **let your local AI read the repo and initialize `MyBrainOS` for you**. You only do 3 things AI cannot do for you: **pick the folder, feed real material, and spend 2 minutes approving candidates**.

<p align="center">
  <img src="./assets/03-quickstart-guide.png" alt="BrainOS Human-AI Division & 5 Local AI Prompts Playbook" width="960" />
</p>

1. **Prompt ① — Let AI Read & Build Your Vault**: Open the downloaded `brainos` folder in your local AI tool and ask it to read `README.md`, `docs/architecture.md`, and `templates/empty-vault/AGENTS.md`, then copy `templates/empty-vault/`, `prompts/`, and `card-schema-spec.md` into `~/Documents/MyBrainOS` for you.
2. **Prompt ② — Cold Start + Style Fingerprint**: Switch your AI tool to `MyBrainOS` (optionally open the same folder in Obsidian). Answer 5–6 interview questions (`prompts/03`) and drop 3–5 representative writings into `raw/_投放箱/` so AI builds your `style-fingerprint` via two-round blind testing.
3. **Prompt ③ — Daily Cleaning + 2-Min Human Approval**: Drop meeting notes, articles, and finished drafts into `raw/_投放箱/`. Ask AI to extract candidates into `cleaned/` using `brain-periodic-clean` & `prompts/02` (never writing directly to formal cards); you spend 2 minutes approving before AI runs G1–G8 checks.
4. **Prompt ④ — Feed Your Brain When Working**: Ask AI to load your core cognition, style fingerprint, real `cases/`, and verified `🔒` quotes before writing, making decisions, or drafting replies.
5. **Prompt ⑤ — 3-Min Weekly Health Check**: Ask AI once a week to run `brain-periodic-clean` Section 5 and surface only the top 3 items (pending backlog, cognition gaps, recurring retrieval misses, or unused strong cards).

For all copy-paste prompts and the lightweight Web AI setup, see [**docs/QUICKSTART.md**](./docs/QUICKSTART.md).

---

## Repository Layout

- `templates/empty-vault/`: Ready-to-use 7-space vault skeleton, complete `AGENTS.md` / `CLAUDE.md`, core templates, and 2 base maintenance skills (`style-fingerprint-builder` & `brain-periodic-clean`)
- `templates/demo-vault/`: Complete sandbox vault with 6 sample card types + 1 intentionally AI-flavored bad card for testing
- `templates/card-schema-spec.md`: 10-type slice routing & 6-card frontmatter schema specification
- `prompts/`: Full production prompt suite (01 cross-AI protocol, 02 ingestion & compilation, 03 life timeline & style fingerprint, 04 companion & pre-review guard, 05 anti-AI-flavor rules + JSON, 06 periodic maintenance & G1–G8 gate specs)
- `docs/`: `QUICKSTART.md`, `architecture.md`, and forward-looking specs (`mcp-rest-contract.md`, `web-console-spec.md`)

*(Note: Application-layer business workflows and vertical skills are intentionally kept outside this neutral base repository and can be plugged into `04-技能库/` as needed.)*

---

## Roadmap

- [x] **Open-Source Base (Current)**: 7-space Markdown vault skeleton, sandbox demo vault, cross-AI protocol hub, full prompt suite, style fingerprint builder, anti-AI-flavor lexicon, periodic cleaning & G1–G8 gate specs, visual + written quickstart manual
- [ ] **Local Companion Kernel (In Separate Development)**: Zero-dependency single-binary CLI + stdio MCP Server + one-click host connector + local Warm-Paper / Dark-Gold Web Console (100% compatible with existing BrainOS folders)
- [ ] **Connectors & Ecosystem**: Desktop installers, existing-note health scanner & importer, community base extensions

---

## About & Contact

Initiated and maintained by **Youcan Huang (黄有璨)** and **AI + Super OPC/OPT Alliance**.

| Connect via WeCom (Enterprise WeChat) | Links |
| :---: | :---: |
| <img src="./assets/wechat-laohuang-qr.png" width="220" alt="Youcan Huang WeCom QR Code" /> | **Official Website**: [ip.lhbl.com.cn/alliance](https://ip.lhbl.com.cn/alliance/)<br><br>**Quickstart Manual**: [docs/QUICKSTART.md](./docs/QUICKSTART.md)<br><br>**Issues & Feedback**: [GitHub Issues](../../issues) |

---

## License

Licensed under the **Apache License 2.0**. All your data stays 100% on your own local drive.
