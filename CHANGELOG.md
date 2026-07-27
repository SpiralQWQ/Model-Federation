# Changelog

All notable changes to [Model Federation](https://github.com/SpiralQWQ/model-federation) are documented here.

## [7.1] — 2026-07-19

- **All 6 spec files pipelined**: collaboration / code_review / superpowers / vision_rules / log_templates / billing_rules — all upgraded to Phase 2→3→4 pipeline format with quality gates (Qwen+GLM ≥9.5)
- **billing_rules.md upgraded**: Added session token accumulation table + log header integration format + auto-trigger note
- **log_templates.md focused**: Changed from "programmer log + collaboration log" hybrid → dedicated collaboration log template (with Token billing line requirement)
- **code_review.md rewritten**: Legacy checklist → general 5-dimension review pipeline
- **[Link] [dev-log-tool](https://github.com/SpiralQWQ/dev-log-tool)**: Both repos share unified spec format; billing_rules available as cross-repo reference for programmer logs

## [7.0] — 2026-07-18

- **Architecture overhaul**: 627-line monolithic template → ~140-line core rules + JIT routing table + `spec/` modular directory (6 files)
- **GLM quality gate**: File writes require GLM quality score ≥ 9.8/10 — every output is third-party verified
- **Quantified data pipeline**: ActivityWatch time categories + onefetch repo snapshots + git commit stats + terminal history auto-archived
- **Key masking mandate**: All API Keys / Tokens / passwords auto-redacted with `***` in logs
- **3-way config consistency check**: Auto-verify CLAUDE.md / memory rules / spec template alignment

## [6.0] — 2026-06-22

- **Ticket Lock**: Physical file-system gate blocks Edit/Write/git-commit without synergy
- **Open Source Release**: Full template package with zero hardcoded keys or paths
- **Gemini 3.5 Flash**: Confirmed and deployed for four-party consultations
- **Anti-Cheat Payload**: Raw code passthrough mandatory — no more sending summaries to models
- **Technical Arbitration**: DeepSeek judges Qwen/GLM output, rejects bad advice publicly
- **Three-Gate Checkpoint**: Prevents skipping synergy on long multi-step tasks

## [5.x] — 2026-06-21—2026-06-22

- Dual router scripts (Qwen + GLM) with 14 model types
- Physical log mandate (Log = Truth)
- Autonomous Intent Sniffer replacing keyword matching
- Serial 3-party pipeline (DS→Qwen→GLM→DS)
