# Contributing to Model Federation

Thanks for your interest in contributing! 🎉 PRs and issues are welcome — this project grew out of real developer pain, and every contribution helps.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Report a Bug](#how-to-report-a-bug)
- [Feature Requests](#feature-requests)
- [Development Setup](#development-setup)
- [Before You Submit](#before-you-submit)
- [Pull Request Process](#pull-request-process)
- [Style Guide](#style-guide)

## Code of Conduct

Be respectful. This project is maintained by an independent developer in spare time — treat every contribution (and contributor) the way you'd like to be treated.

## How to Report a Bug

Open a [GitHub Issue](https://github.com/SpiralQWQ/model-federation/issues/new) and include:

- **Your OS and Python version** (`python --version`)
- **Claude Code version** (`claude --version`)
- **The exact error message** (copy-paste, don't paraphrase)
- **Steps to reproduce**, ideally with a minimal script
- Whether the issue affects a deployed setup (`~/.claude/scripts/`) or repo-local runs

> For security vulnerabilities, do **not** open a public issue — see [SECURITY.md](SECURITY.md).

## Feature Requests

Describe the problem you're solving, not just the feature. A good template:

- **Problem**: what doesn't work today?
- **Proposed solution**: how would you fix it?
- **Alternative**: what else did you consider?

We're especially interested in:
- Additional model-provider integrations (following the `MODEL_REGISTRY` pattern)
- Platform-specific hook implementations (Linux/macOS)
- Security hardening

## Development Setup

```bash
# 1. Clone
git clone https://github.com/SpiralQWQ/model-federation.git
cd model-federation

# 2. (Optional) Create a venv
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# 3. Verify scripts compile & templates are valid
python -m py_compile scripts/*.py
python -c "import json; [json.load(open(f, encoding='utf-8-sig')) for f in ['settings.template.json','mcp.template.json']]"

# 4. Local smoke test (no API key needed)
python scripts/dashscope_router.py --list
python scripts/check_synergy_ticket.py Write README.md   # expect: exit 0 (non-source file, no-op)
```

> All router scripts use only the Python standard library — **no `pip install` required** for core functionality. `Pillow` is an optional extra for `vision_analyzer.py` image downscaling.

## Before You Submit

- [ ] Scripts compile: `python -m py_compile scripts/*.py`
- [ ] Templates are valid JSON
- [ ] No hardcoded API keys / tokens / absolute paths in your diff
- [ ] Changes to `scripts/*_router.py` or `spec/*.md` keep the documented CLI flags and spec format
- [ ] README / CHANGELOG updated if the change is user-visible

## Pull Request Process

1. Fork the repo and create a branch from `master`: `git checkout -b feature/your-change`.
2. Make your changes, following the style guide.
3. Run the checks in [Before You Submit](#before-you-submit).
4. Open a PR with a clear title (`fix:`, `feat:`, `docs:`, `perf:`, `refactor:`) and a description of what & why.
5. Reference any related issue.

Your PR will be reviewed promptly. Large structural changes are best discussed in an issue first.

## Style Guide

- **Python**: PEP 8, stdlib-only imports, English variable names with Chinese docstrings (match the existing style).
- **Docs**: keep README (EN) and README_zh (中文) in sync; placeholders use the `<YOUR_*>` convention.
- **Commits**: Conventional Commits (`fix:`, `feat:`, `docs:`, `chore:`, `refactor:`).
- **Spec files**: keep the three-part header (`所属管线` / `触发方式` / `质量门禁`) and the `质检门禁` section at the end.

---

*Questions? Open a discussion or issue — we'd love to hear from you.*
