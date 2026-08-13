<p align="center">
  <img src="cover_seedream.jpg" alt="Model Federation" width="800">
</p>

<p align="center">
  <a href="README_zh.md"><kbd>🇨🇳 中文</kbd></a> · <kbd>🇺🇸 English</kbd>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-7.2-blue" alt="Version">
  <img src="https://img.shields.io/badge/python-3.10+-green" alt="Python">
  <img src="https://img.shields.io/badge/license-MIT-brightgreen" alt="License">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey" alt="Platform">
  <img src="https://img.shields.io/badge/PRs-welcome-orange" alt="PRs Welcome">
  <img src="https://img.shields.io/github/actions/workflow/status/SpiralQWQ/model-federation/ci.yml?branch=master&label=CI" alt="CI">
</p>

<h1 align="center">Model Federation V7.2</h1>
<p align="center"><b>Local Multi-Model Federation Agent for Claude Code</b></p>

<p align="center">
  <i>DeepSeek orchestrates. Qwen performs surgery. GLM inspects. Gemini audits.<br>
  Four AI models. One airtight workflow. Zero unverified code commits.</i>
</p>

---

## Table of Contents

- [✨ Features](#-features)
- [🧠 How It Works](#-how-it-works)
- [📦 Requirements](#-requirements)
- [🚀 Quick Start](#-quick-start)
- [🔧 Configuration](#-configuration)
- [📁 Project Structure](#-project-structure)
- [🔍 End-to-End Workflow](#-end-to-end-workflow)
- [📈 Companion Projects](#-companion-projects)
- [❓ FAQ](#-faq)
- [📜 Changelog](#-changelog)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [💛 Support](#-support)

---

## ✨ Features

This system transforms your Claude Code into a multi-model development team. It uses a **modular architecture** — core rules live in `CLAUDE.template.md` (~140 lines), detailed protocols in `spec/` loaded on demand via a Just-In-Time (JIT) routing table.

| Component | What It Does |
|:---------:|------|
| 🔍 | **Intent Sniffer** — classifies every query (code? reasoning? vision? chat?) |
| 🧵 | **JIT Routing Table** — loads detailed specs from `spec/` only when needed |
| 🔧 | **Qwen Surgeon** — code rewrite, optimization, syntax checking |
| 🔬 | **GLM Inspector** — edge cases, semantic check, quality gate (≥9.8/10) |
| ⚖️ | **DeepSeek Arbiter** — judges all outputs, adopts right, rejects wrong |
| 🔐 | **Gemini Auditor** — security scan & final compliance check (keyword "四方") |
| 🎫 | **Ticket Lock** — physical gate before Edit/Write/git-commit |
| 📊 | **Quantified Data** — ActivityWatch + onefetch + git stats → daily journal (via [dev-log-tool](https://github.com/SpiralQWQ/dev-log-tool)) |

**Why multi-model?** A single model has blind spots. This federation routes each task to the model that excels at it, cross-validates with an independent inspector, and arbitrates disagreements — then enforces the whole process with a physical ticket lock so nothing ships unverified.

---

## 🧠 How It Works

```
User Prompt
    │
    ▼
┌──────────────────────────────────────┐
│      Intent Sniffer (DeepSeek)        │  ◀── core (~140 lines)
│  + JIT Routing Table → spec/*.md     │  ◀── loaded on demand
└──────────┬───────────────────────────┘
           │
    ┌──────▼──────┐     ┌──────────────┐     ┌─────────────┐
    │  Qwen        │ ──▶ │  GLM         │ ──▶ │  DeepSeek   │
    │  Surgeon     │     │  Inspector   │     │  Arbiter    │
    │  (qwen3-     │     │  (glm-4.5-air│     │  (v4-pro)   │
    │   coder-plus)│     │ / glm-4.6v-  │     │             │
    │              │     │  flash)      │     │             │
    └──────┬───────┘     └──────┬───────┘     └──────┬──────┘
           │                    │                     │
           └────────────────────┴─────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │  Physical Log + Ticket │
                    │  + Quantified Data     │
                    └───────────────────────┘

Keyword "四方" ──▶ + Gemini 3.5 Flash (Security Auditor)
```

### Ticket Lock (The Physical Gate)

```
Before Edit/Write ──▶ check_synergy_ticket.py ──▶ No ticket? BLOCKED
Before git commit  ──▶ pre-commit hook          ──▶ No ticket? BLOCKED
After commit        ──▶ post-commit              ──▶ Tickets consumed
```

This is not a "please remember" rule. It's operating-system-level enforcement. Every core-code change carries a physical ticket issued by the router scripts, and `git commit` verifies it — no ticket, no commit.

---

## 📦 Requirements

| Requirement | Minimum | Check |
|------------|:-------:|-------|
| Python | 3.10+ | `python --version` |
| Node.js | 18+ | `node --version` |
| Claude Code | latest | `claude --version` |
| OS | Windows 10+ / macOS 12+ / Ubuntu 20.04+ | — |

> ℹ️ **Zero third-party Python dependencies.** All router scripts use only the Python standard library. Optional: `Pillow` enables image downscaling in `vision_analyzer.py` (auto-fallback to raw encoding without it).

---

## 🚀 Quick Start

### Step 1 — Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

### Step 2 — Get API Keys

You need **at least 2 keys** for the full experience (3 recommended):

| Provider | Sign Up | Key Models | Cost |
|----------|---------|-----------|:----:|
| **DeepSeek**<br><sub>(or Anthropic)</sub> | [platform.deepseek.com](https://platform.deepseek.com/) → API Keys | deepseek-v4-pro | Pay-per-use |
| **Qwen (Alibaba)** | [dashscope.aliyun.com](https://dashscope.aliyun.com/) → API Key | qwen3-coder-plus<br>qwen-max<br>qwen-vl-max | Free tier |
| **GLM (Zhipu)** | [open.bigmodel.cn](https://open.bigmodel.cn/) → API Keys | glm-4.5-air<br>glm-4.6v-flash | Free tier |
| **Gemini**<br><sub>(optional)</sub> | [aistudio.google.com](https://aistudio.google.com/apikey) | gemini-3.5-flash | Free tier |
| **Suitui-AI**<br><sub>(optional)</sub> | [xskill.ai](https://www.xskill.ai/) | Seedance/Hailuo | Credits |

> 💡 **Not using DeepSeek?** Remove `ANTHROPIC_BASE_URL` from `settings.template.json` and point `ANTHROPIC_API_KEY` to [Anthropic's Console](https://console.anthropic.com/).

### Step 3 — Deploy Configs

```bash
cp settings.template.json ~/.claude/settings.json
cp CLAUDE.template.md   ~/.claude/CLAUDE.md
cp mcp.template.json    ~/.claude/.mcp.json
mkdir -p ~/.claude/scripts
cp scripts/*.py         ~/.claude/scripts/
```

### Step 4 — Fill In Placeholders

Edit `~/.claude/settings.json`, then open `~/.claude/CLAUDE.md`, `~/.claude/.mcp.json` and the copied `spec/` files. Replace **every** placeholder — anything in angle brackets (`<YOUR_...>`) — with your real values:

- `<YOUR_API_KEY_HERE>` / `<YOUR_QWEN_API_KEY>` / `<YOUR_GEMINI_API_KEY>` / `<YOUR_XSKILL_API_KEY>` / `<YOUR_GLM_API_KEY>` — your API keys
- `<YOUR_WORKSPACE>` — the absolute path to your project directory (used by file permissions, MCP servers, and spec/ examples)
- `<YOUR_EDGE_PATH>` — path to your Edge browser executable (Playwright MCP only)

### Step 5 — Deploy Ticket Lock

> ⚠️ Run this inside **your target project's repository**, not in the model-federation clone — otherwise the hook is installed into the clone's own `.git/`.

```bash
cd /path/to/your/project
cp /path/to/model-federation/scripts/pre-commit.template .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

### Step 6 — Deploy Spec Directory

Copy `spec/` to your project root (required for the JIT routing table):

```bash
cp -r spec/ /path/to/your/project/spec/
```

> Without `spec/`, multi-model arbitration and quality gates fall back to inline defaults.

### Step 7 — Launch

```bash
claude
```

Ask a technical question. If you see an `Intent_Sniffer` YAML block and `🔗` logs, you're live.

---

## 🔧 Configuration

### API Keys (env)

All keys are read from environment variables injected by `settings.json` — **never hardcoded**:

| Variable | Provider | Used By |
|----------|----------|---------|
| `ANTHROPIC_API_KEY` | DeepSeek / Anthropic | Claude Code core (Intent Sniffer, Arbiter) |
| `QWEN_API_KEY` | Alibaba DashScope | `dashscope_router.py`, `vision_analyzer.py` |
| `GLM_API_KEY` | Zhipu GLM | `glm_router.py`, `vision_analyzer.py` |
| `GEMINI_API_KEY` | Google | `vision_analyzer.py` (Gemini backend) |
| `XSKILL_API_KEY` | Suitui-AI | third-party image/video generation |
| `OSS_ACCESS_KEY_ID` / `OSS_ACCESS_KEY_SECRET` / `OSS_BUCKET_NAME` / `OSS_ENDPOINT` | Alibaba OSS | video upload for `video_understanding` (optional) |

### MCP Servers (mcp.template.json)

| Server | Purpose |
|--------|---------|
| `filesystem` | File access scoped to your workspace |
| `ffmpeg` | Video/audio processing |
| `minimax-mcp` | TTS / audio generation |
| `playwright-edge` | Browser automation (Edge) |
| `apiz` | MCP gateway (needs its own API key) |
| `unity-editor-mcp` | Unity Editor control |

---

## 📁 Project Structure

```
model-federation/
├── LICENSE                    ← MIT
├── README.md / README_zh.md   ← EN / 中文
├── CHANGELOG.md / CHANGELOG_zh.md
├── CLAUDE.template.md         (~140 lines) Core rules + JIT routing table
├── settings.template.json     Env + permissions + hook template — all placeholders
├── mcp.template.json          (6 servers) MCP configuration template
├── requirements.txt           Zero mandatory deps (Pillow optional)
├── assets/                    Donation QR codes
├── scripts/
│   ├── dashscope_router.py    (870+ lines) Qwen full-model router + ticket issuer
│   ├── glm_router.py          (400+ lines) GLM full-model router + ticket issuer
│   ├── vision_analyzer.py     (360+ lines) Multi-backend vision (parallel dual-validation)
│   ├── check_synergy_ticket.py  Ticket Lock hook (PreToolUse — blocks Edit/Write)
│   └── pre-commit.template    Git hook (blocks commit without ticket)
├── spec/                      ⬅ Modular specs, loaded by JIT routing table
│   ├── collaboration.md       三/四方协同协议 (pipeline)
│   ├── code_review.md         代码审查 5 维度 (pipeline)
│   ├── superpowers.md         Superpowers 技能清单
│   ├── vision_rules.md        多模态视觉双规
│   ├── image_gen.md           生图生视频管线
│   ├── dual_engine.md         百炼 DashScope 路由
│   ├── glm_routing.md         GLM 模型路由
│   ├── opencode_routing.md    OpenCode 选型参考
│   ├── log_templates.md       协同日志模板
│   ├── data_toolchain.md      数据采集工具链
│   └── billing_rules.md       Token 计费规则
```

---

## 🔍 End-to-End Workflow

```
User: "review this function"
    │
    ▼
[Intent Sniffer] → Domain: Coding, Need_Synergy: True
    │
    ▼
[Read] Extract real source code (never summarized)
    │
    ▼
[Payload] Write to temp file (bypasses CMD 8191-char limit)
    │
    ▼
[Qwen] dashscope_router.py code --role "Surgeon" --ticket-for file.py
    │  → Generates optimization patch, issues .claude/synergy_locks/file.py.ticket
    ▼
[GLM] glm_router.py semantic --role "Inspector"
    │  → Receives Qwen's output + original code, finds edge cases Qwen missed
    ▼
[DeepSeek] Arbitrate: adopt/reject each suggestion
    │
    ▼
[Physical Evidence] Read log files, display proof
    │
    ▼
[GC] Clean temp files
    │
    ▼
[User] Receives single authoritative conclusion
```

---

## 📈 Companion Projects

Quantified data collection is provided by the **companion repo** — model-federation focuses on model routing and collaboration, while `dev-log-tool` handles journal archiving + data collection:

| Repo | GitHub | Gitee | Role |
|------|--------|-------|------|
| **model-federation** | [SpiralQWQ/model-federation](https://github.com/SpiralQWQ/model-federation) | [Spiral_QWQ/model-federation](https://gitee.com/Spiral_QWQ/model-federation) | Model routing, Ticket Lock, spec/ |
| **dev-log-tool** | [SpiralQWQ/dev-log-tool](https://github.com/SpiralQWQ/dev-log-tool) | [Spiral_QWQ/dev-log-tool](https://gitee.com/Spiral_QWQ/dev-log-tool) | Log templates, collection scripts, workflow |

Both repos are independently published but designed to work together. After deploying model-federation, also pull dev-log-tool for the complete logging workflow.

---

## ❓ FAQ

<details>
<summary><b>Q: Can I use only Qwen without GLM?</b></summary>
Yes. Simply leave <code>GLM_API_KEY</code> unconfigured. The system auto-degrades to DS+Qwen dual-mode and logs the degradation reason.
</details>

<details>
<summary><b>Q: How much latency does tri-party add?</b></summary>
10–30 seconds. Simple queries take the fast lane and skip synergy entirely.
</details>

<details>
<summary><b>Q: Where are the log files?</b></summary>
<code>./模型协同日志/</code> in your project root. ~1–2 KB each, 1,000 entries ≈ 2 MB. The directory is auto-created and git-ignored.
</details>

<details>
<summary><b>Q: Can I bypass the ticket lock?</b></summary>
No. <code>Edit</code>/<code>Write</code> on source files are intercepted by a PreToolUse hook. <code>git commit</code> is intercepted by a pre-commit hook. Raw Bash redirects are caught by the commit hook.
</details>

<details>
<summary><b>Q: What is the GLM quality gate?</b></summary>
Before any file write (config changes, CLAUDE.md edits, etc.), the output must pass a GLM quality check with score ≥ 9.8/10. Every line of output is third-party verified before landing.
</details>

<details>
<summary><b>Q: Which spec files are loaded for which scenarios?</b></summary>
The JIT routing table in <code>CLAUDE.template.md</code> maps 11 scenarios (synergy, code review, vision, image gen, DashScope, GLM, OpenCode, logging, data collection, billing, security audit) to <code>spec/*.md</code>. The relevant spec is read only when its trigger word appears.
</details>

---

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

---

## 🤝 Contributing

Found a bug? Have a feature idea? Open an issue or PR. Include:

- Your OS and Python version
- Exact error message or unexpected behavior
- Steps to reproduce

PRs welcome — especially for:
- Additional model provider integrations
- Platform-specific hook implementations
- Security hardening

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📄 License

[MIT](LICENSE) © Spiral

---

## 💛 Support

If this project has helped you in any way, you're welcome to buy me a coffee. It's completely voluntary — the project stays free and open-source regardless. For an independent developer, every small token of appreciation matters.

<p align="center">
  <img src="assets/donate_wechat.jpg" alt="WeChat Pay" width="200">
  <img src="assets/donate_alipay.jpg" alt="Alipay" width="200">
</p>

<p align="center"><i>Thanks for reading all the way down here. 🙏</i></p>
