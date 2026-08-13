# Security Policy

Model Federation is a **template / configuration package** — it contains no deployed service and processes no user data itself. However, the router scripts make authenticated calls to third-party LLM APIs, so the security posture below still matters.

## Supported Versions

| Version | Supported |
|---------|-----------|
| 7.x     | ✅ Yes |
| < 7.0   | ❌ No (please upgrade) |

## Security Model

- **No secrets in the repo.** All API keys are read from environment variables injected by `settings.json`. The templates in this repo contain only `<YOUR_*>` placeholders.
- **Runtime artifacts are git-ignored.** `模型协同日志/` (collaboration logs), `.claude/synergy_locks/` (tickets), `daily_data*.json`, `.env` are never committed.
- **Input validation** in `vision_analyzer.py` restricts image types and rejects decompression-bomb pixel counts.

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.** Instead, report privately:

- GitHub: use the [Private vulnerability reporting](https://github.com/SpiralQWQ/model-federation/security/advisories/new) form (if enabled on the repo), or
- Open a regular issue with `[SECURITY]` in the title and *minimal* detail, then provide full detail via a follow-up channel the maintainer requests.

Please include:

1. Affected script / file and version
2. A description of the vulnerability and its impact
3. Steps to reproduce (or a proof-of-concept)
4. Any suggested fix

## Response Expectations

- **Acknowledgment**: within 3 business days.
- **Assessment**: the maintainer will confirm validity and severity, and keep you informed.
- **Fix**: a patched release or commit, coordinated with disclosure timing. Credit for the report is given unless you prefer anonymity.

## Scope

The following are **out of scope** (by design, not vulnerabilities):

- Users who hardcode their own API keys into these templates (the templates only provide placeholders).
- Security of third-party services (DashScope, Zhipu, Google, OpenAI, Suitui-AI) — report to the respective provider.
- The companion repo [dev-log-tool](https://github.com/SpiralQWQ/dev-log-tool) — report there.
