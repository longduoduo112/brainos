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

## 5-Step Local Quickstart

<p align="center">
  <img src="./assets/03-quickstart-guide.png" alt="BrainOS 5-Step Local Quickstart Guide" width="960" />
</p>

1. **Download & Initialize**: Click `Code → Download ZIP` (or `git clone`), copy `templates/empty-vault/` to a local folder such as `~/Documents/MyBrainOS`, and copy `prompts/` + `templates/card-schema-spec.md` inside for AI reference.
2. **Connect Any AI Tool**: Open `MyBrainOS` in Claude Code, Codex, Cursor, Antigravity, or OpenClaw and instruct it to read root `AGENTS.md` first (or upload `AGENTS.md`, `01-我是谁.md`, `核心认知`, and `表达指纹` into any web AI project). Optionally open the same folder in **Obsidian**.
3. **10-Minute Cold Start**: Run the interview prompt in `prompts/03` (for blank-slate users) or drop 3–5 representative writings into `06-原始素材与日志/raw/_投放箱/` and run `04-技能库/style-fingerprint-builder/SKILL.md` to build your voice fingerprint.
4. **Daily 4-Step Loop**: Drop raw notes into `_投放箱/` → ask AI to clean & propose candidates into `07-索引与自进化引擎/cleaned/` using `prompts/02` and `brain-periodic-clean` → spend 2 minutes approving → commit with `prompts/05` & `prompts/06` G1–G8 checks and weekly health reviews.
5. **Feed AI Real Context**: Try the side-by-side test using `templates/demo-vault/` before and after mounting BrainOS to see the immediate jump in specificity, attribution, and human tone.

For the full copy-paste prompt guide and FAQ, see [**docs/QUICKSTART.md**](./docs/QUICKSTART.md).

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
