# Changelog

All notable changes to [Model Federation](https://github.com/SpiralQWQ/model-federation) are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [7.2] - 2026-08-13

### Fixed
- **dashscope_router.py native API param routing**: `_call_dashscope_native` matched task params by model-name substring (`"t2i" in model`), which is always false for `wan2.7-image-pro` — `--size` / `--n` / `--seed` were silently dropped. Now routes by `task_type` (`image_gen` / `video_gen_t2v` / `video_gen_i2v`).
- **dashscope_router.py async task query endpoint**: `get_dashscope_result` built `/services/aigc/text2image/image-synthesis/{task_id}`; corrected to the universal `GET /api/v1/tasks/{task_id}`.
- **dashscope_router.py out-of-box usability**: the module-level `QWEN_API_KEY` check exited even for `--list` / help without a key; the check now lives in the call layer, so listing models and help work key-free and real calls return a clear error.

### Added
- **MIT LICENSE** file (© 2026 Spiral), matching the README declaration.
- **5 new spec files** completing the JIT routing table to 11: `data_toolchain.md`, `dual_engine.md`, `glm_routing.md`, `image_gen.md`, `opencode_routing.md`.
- **CONTRIBUTING.md** and **SECURITY.md** — open-source contribution & vulnerability disclosure guidelines.
- **GitHub Actions CI** (`.github/workflows/ci.yml`) — Python syntax compile + template JSON validation + spec link check on every push/PR.
- **vision_analyzer.py** full backend documentation (qwen / gemini / glm / openai / parallel / auto) in the module docstring.

### Changed
- **README.md / README_zh.md rewritten** to open-source best practices: Table of Contents, badge set, 7-step Quick Start, configuration reference, 11-spec project structure, EN/中文 parity.
- **Version unified to V7.2** across README, `CLAUDE.template.md`, and changelogs (previously README 7.1 vs template 7.0).
- **Placeholder convention standardized** to `<YOUR_*>` (e.g. `<YOUR_WORKSPACE>`, `<YOUR_EDGE_PATH>`), with explicit "replace every placeholder" instructions for out-of-the-box setup.
- **settings.template.json / mcp.template.json pruned** of personal entries (agentmemory hooks, RTK, codegraph, Hunyuan, SiliconFlow, local docx path) — pure open-source templates now.
- **Cover image** `cover_seedream.png` (6.4 MB) → `cover_seedream.jpg` (273 KB).
- **.gitignore** extended with `.env` / `.venv/` / `venv/`.

### Security
- Full-repository and git-history sensitive-information scan (API keys, tokens, absolute paths, emails, private keys): **0 leaks**.
- All API keys remain env-var driven; collaboration logs and synergy tickets stay git-ignored.

## [7.1] - 2026-07-19

### Changed
- **All 6 spec files pipelined**: collaboration / code_review / superpowers / vision_rules / log_templates / billing_rules — upgraded to Phase 2→3→4 pipeline format with quality gates (Qwen+GLM ≥9.5).
- **billing_rules.md upgraded**: session token accumulation table + log-header integration format + auto-trigger note.
- **log_templates.md focused**: from "programmer log + collaboration log" hybrid → dedicated collaboration log template (with Token billing line requirement).
- **code_review.md rewritten**: legacy checklist → general 5-dimension review pipeline.
- **dev-log-tool linkage**: both repos share unified spec format; billing_rules available as cross-repo reference.

## [7.0] - 2026-07-18

### Changed
- **Architecture overhaul**: 627-line monolithic template → ~140-line core rules + JIT routing table + `spec/` modular directory.

### Added
- **GLM quality gate**: file writes require GLM quality score ≥ 9.8/10 — every output is third-party verified.
- **Quantified data pipeline**: ActivityWatch time categories + onefetch repo snapshots + git commit stats + terminal history auto-archived.
- **Key masking mandate**: all API Keys / Tokens / passwords auto-redacted with `***` in logs.
- **3-way config consistency check**: auto-verify CLAUDE.md / memory rules / spec template alignment.

## [6.0] - 2026-06-22

### Added
- **Ticket Lock**: physical file-system gate blocks Edit/Write/git-commit without synergy.
- **Gemini 3.5 Flash**: confirmed and deployed for four-party consultations.
- **Anti-cheat payload**: raw code passthrough mandatory — no more sending summaries to models.
- **Technical arbitration**: DeepSeek judges Qwen/GLM output, rejects bad advice publicly.
- **Three-gate checkpoint**: prevents skipping synergy on long multi-step tasks.

### Changed
- **Open Source Release**: full template package with zero hardcoded keys or paths.

## [5.x] - 2026-06-21—2026-06-22

### Added
- Dual router scripts (Qwen + GLM) with 14 model types.
- Autonomous Intent Sniffer replacing keyword matching.
- Serial 3-party pipeline (DS→Qwen→GLM→DS).

### Changed
- Physical log mandate (Log = Truth).
