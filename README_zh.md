<p align="center">
  <img src="cover_seedream.jpg" alt="Model Federation" width="800">
</p>

<p align="center">
  <kbd>🇨🇳 中文</kbd> · <a href="README.md"><kbd>🇺🇸 English</kbd></a>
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
<p align="center"><b>Claude Code 本地多模型联邦 Agent 架构</b></p>

<p align="center">
  <i>DeepSeek 决策调度 · Qwen 主刀手术 · GLM 质检挑刺 · Gemini 安全审计<br>
  四个 AI 模型，一套防偷懒管线，零未审查代码提交。</i>
</p>

---

## 目录

- [✨ 特性](#-特性)
- [🧠 工作原理](#-工作原理)
- [📦 环境要求](#-环境要求)
- [🚀 快速开始](#-快速开始)
- [🔧 配置说明](#-配置说明)
- [📁 项目结构](#-项目结构)
- [🔍 完整工作流](#-完整工作流)
- [📈 配套项目](#-配套项目)
- [❓ 常见问题](#-常见问题)
- [📜 变更日志](#-变更日志)
- [🤝 参与贡献](#-参与贡献)
- [📄 开源协议](#-开源协议)
- [💛 支持一下](#-支持一下)

---

## ✨ 特性

这套系统把你的 Claude Code 变成一个多模型开发团队。采用**模块化架构**——核心规则在 `CLAUDE.template.md`（约 140 行），详细协议在 `spec/` 目录，由 Just-In-Time（JIT）路由表按需加载。

| 组件 | 作用 |
|:--:|------|
| 🔍 | **意图嗅探器** —— 判断每个提问的类型（代码？推理？视觉？闲聊？） |
| 🧵 | **JIT 路由表** —— 只在实际需要时才加载 `spec/` 里的详细协议 |
| 🔧 | **Qwen 主刀** —— 代码重写、优化、语法检查 |
| 🔬 | **GLM 质检** —— 边界条件、语义校验、评分门禁（≥9.8/10） |
| ⚖️ | **DeepSeek 仲裁** —— 评判所有输出，采纳对的、驳回错的 |
| 🔐 | **Gemini 审计** —— 安全扫描 + 最终合规检查（关键词「四方」触发） |
| 🎫 | **通行证锁** —— Edit/Write/git-commit 前的物理拦截 |
| 📊 | **量化采集** —— ActivityWatch + onefetch + git 统计 → 每日日志（由 [dev-log-tool](https://github.com/SpiralQWQ/dev-log-tool) 提供管线） |

**为什么用多模型？** 单一模型有盲区。这套联邦把每个任务路由到最擅长的模型，用独立质检方交叉验证，再由仲裁官裁决分歧——最后用物理通行证锁强制整个流程，没有未审查的代码能上线。

---

## 🧠 工作原理

```
用户提问
    │
    ▼
┌──────────────────────────────────────┐
│        意图嗅探器 (DeepSeek)           │  ◀── 核心规则(~140行)
│  + JIT 路由表 → spec/*.md            │  ◀── 按需加载
└──────────┬───────────────────────────┘
           │
    ┌──────▼──────┐     ┌──────────────┐     ┌─────────────┐
    │  Qwen 百炼   │ ──▶ │  GLM 智谱     │ ──▶ │  DeepSeek   │
    │  主刀医生     │     │  质检护士      │     │  仲裁官      │
    │  (qwen3-     │     │  (glm-4.5-air │     │  (v4-pro)   │
    │   coder-plus)│     │ / glm-4.6v-   │     │             │
    │              │     │  flash)       │     │             │
    └──────┬───────┘     └──────┬───────┘     └──────┬──────┘
           │                    │                     │
           └────────────────────┴─────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │  物理日志 + 通行证签发   │
                    │  + 量化数据采集         │
                    └───────────────────────┘

关键词「四方」──▶ + Gemini 3.5 Flash (安全合规官)
```

### 通行证锁（物理拦截）

```
Edit/Write 前  ──▶ check_synergy_ticket.py ──▶ 无证? BLOCKED
git commit 前  ──▶ pre-commit hook          ──▶ 无证? BLOCKED
commit 完成后   ──▶ post-commit              ──▶ 通行证核销
```

这不是「请记住」的软约束。这是操作系统级的物理拦截——每一处核心代码改动都带着路由脚本签发的物理通行证，`git commit` 会查验它：无证，不放行。

---

## 📦 环境要求

| 项目 | 最低版本 | 检查方式 |
|------|:--:|------|
| Python | 3.10+ | `python --version` |
| Node.js | 18+ | `node --version` |
| Claude Code | 最新 | `claude --version` |
| 操作系统 | Windows 10+ / macOS 12+ / Ubuntu 20.04+ | — |

> ℹ️ **零第三方 Python 依赖。** 所有路由脚本仅用 Python 标准库。可选：`Pillow` 可为 `vision_analyzer.py` 提供图片缩放（没有时会自动回退到原始编码）。

---

## 🚀 快速开始

### 第一步 —— 安装 Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

### 第二步 —— 获取 API Key

完整体验需要**至少 2 把** Key（推荐 3 把）：

| 供应商 | 注册方式 | 核心模型 | 费用 |
|----------|---------|-----------|:----:|
| **DeepSeek**<br><sub>（或用 Anthropic）</sub> | [platform.deepseek.com](https://platform.deepseek.com/) → API Keys | deepseek-v4-pro | 按量 |
| **阿里云百炼 Qwen** | [dashscope.aliyun.com](https://dashscope.aliyun.com/) → 模型广场 → 开通 → API Key | qwen3-coder-plus<br>qwen-max<br>qwen-vl-max | 免费额度 |
| **智谱 AI GLM** | [open.bigmodel.cn](https://open.bigmodel.cn/) → API Keys | glm-4.5-air<br>glm-4.6v-flash | 免费额度 |
| **Google Gemini**<br><sub>（可选——四方会诊用）</sub> | [aistudio.google.com](https://aistudio.google.com/apikey) | gemini-3.5-flash | 免费额度 |
| **Suitui-AI**<br><sub>（可选——图像/视频生成）</sub> | [xskill.ai](https://www.xskill.ai/) | Seedance/Hailuo | 积分 |

> 💡 **不用 DeepSeek？** 删除 `settings.template.json` 中的 `ANTHROPIC_BASE_URL`，将 `ANTHROPIC_API_KEY` 指向 [Anthropic 控制台](https://console.anthropic.com/)。

### 第三步 —— 部署配置

```bash
cp settings.template.json ~/.claude/settings.json
cp CLAUDE.template.md   ~/.claude/CLAUDE.md
cp mcp.template.json    ~/.claude/.mcp.json
mkdir -p ~/.claude/scripts
cp scripts/*.py         ~/.claude/scripts/
```

### 第四步 —— 填入占位符

编辑 `~/.claude/settings.json`，然后打开 `~/.claude/CLAUDE.md`、`~/.claude/.mcp.json` 以及复制过去的 `spec/` 文件。替换**每一个**尖括号占位符（`<YOUR_...>`）：

- `<YOUR_API_KEY_HERE>` / `<YOUR_QWEN_API_KEY>` / `<YOUR_GEMINI_API_KEY>` / `<YOUR_XSKILL_API_KEY>` / `<YOUR_GLM_API_KEY>` —— 你的 API Key
- `<YOUR_WORKSPACE>` —— 你的项目绝对路径（用于文件权限、MCP 服务器、spec/ 示例）
- `<YOUR_EDGE_PATH>` —— Edge 浏览器可执行文件路径（仅 Playwright MCP）

### 第五步 —— 部署通行证锁

```bash
cp scripts/pre-commit.template .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

### 第六步 —— 部署 spec 目录

将 `spec/` 目录复制到你的项目根目录（JIT 路由表需要）：

```bash
cp -r spec/ /path/to/your/project/spec/
```

> 没有 `spec/`，多模型仲裁和质检门禁将回退到内联默认值。

### 第七步 —— 启动

```bash
claude
```

问一个技术问题（如"这个 for 循环怎么优化"）。如果终端出现 `Intent_Sniffer` YAML 块和 `🔗 [双引擎协同]` 日志，部署成功。

---

## 🔧 配置说明

### API Key（环境变量）

所有 Key 都由 `settings.json` 注入的环境变量读取——**绝不硬编码**：

| 变量 | 供应商 | 被谁使用 |
|----------|----------|---------|
| `ANTHROPIC_API_KEY` | DeepSeek / Anthropic | Claude Code 核心（意图嗅探、仲裁） |
| `QWEN_API_KEY` | 阿里云百炼 | `dashscope_router.py`、`vision_analyzer.py` |
| `GLM_API_KEY` | 智谱 GLM | `glm_router.py`、`vision_analyzer.py` |
| `GEMINI_API_KEY` | Google | `vision_analyzer.py`（Gemini 后端） |
| `XSKILL_API_KEY` | Suitui-AI | 第三方图像/视频生成 |
| `OSS_ACCESS_KEY_ID` / `OSS_ACCESS_KEY_SECRET` / `OSS_BUCKET_NAME` / `OSS_ENDPOINT` | 阿里云 OSS | `video_understanding` 视频上传（可选） |

### MCP 服务器（mcp.template.json）

| 服务器 | 用途 |
|--------|------|
| `filesystem` | 限定在你的工作区内的文件访问 |
| `ffmpeg` | 视频/音频处理 |
| `minimax-mcp` | TTS / 语音生成 |
| `playwright-edge` | 浏览器自动化（Edge） |
| `apiz` | MCP 网关（需自己的 API Key） |
| `unity-editor-mcp` | Unity Editor 控制 |

---

## 📁 项目结构

```
model-federation/
├── LICENSE                    ← MIT
├── README.md / README_zh.md   ← EN / 中文
├── CHANGELOG.md / CHANGELOG_zh.md
├── CLAUDE.template.md         (~140行) 核心规则 + JIT 路由表
├── settings.template.json     环境变量 + 权限 + hook 模板 — 全部占位符
├── mcp.template.json          (6个MCP) 服务器配置模板
├── requirements.txt           零强制依赖（Pillow 可选）
├── assets/                    打赏二维码
├── scripts/
│   ├── dashscope_router.py    (870+行) Qwen 全模型路由 + 通行证签发
│   ├── glm_router.py          (400+行) GLM 全模型路由 + 通行证签发
│   ├── vision_analyzer.py     (360+行) 多后端视觉（并行双规验证）
│   ├── check_synergy_ticket.py  通行证锁 Hook (拦截 Edit/Write)
│   └── pre-commit.template    Git Hook (拦截无证 commit)
├── spec/                      ⬅ 模块化规范，JIT 路由表按需加载
│   ├── collaboration.md       三/四方协同协议 (管线)
│   ├── code_review.md         代码审查 5 维度 (管线)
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

## 🔍 完整工作流

```
用户："帮我审查这个函数"
    │
    ▼
[意图嗅探] → Domain: Coding, Need_Synergy: True
    │
    ▼
[Read] 提取真实源码（绝不发摘要）
    │
    ▼
[Payload] 写入 temp 文件（绕过命令行 8191 字符限制）
    │
    ▼
[Qwen] dashscope_router.py code --role "主刀医生" --ticket-for file.py
    │  → 生成优化补丁，签发 .claude/synergy_locks/file.py.ticket
    ▼
[GLM] glm_router.py semantic --role "质检护士"
    │  → 接收 Qwen 结果 + 原始代码，找出 Qwen 遗漏的边界问题
    ▼
[DeepSeek] 仲裁：逐条采纳/驳回
    │
    ▼
[物理举证] Read 日志文件，展示证据
    │
    ▼
[GC] 清理 temp 文件
    │
    ▼
[用户] 收到唯一权威结论
```

---

## 📈 配套项目

量化数据采集由 **companion repo** 提供，model-federation 专注于模型路由与协同，`dev-log-tool` 负责日志归档 + 数据采集：

| 项目 | GitHub | Gitee | 职责 |
|------|--------|-------|------|
| **model-federation** | [SpiralQWQ/model-federation](https://github.com/SpiralQWQ/model-federation) | [Spiral_QWQ/model-federation](https://gitee.com/Spiral_QWQ/model-federation) | 模型路由、通行证锁、spec 规范 |
| **dev-log-tool** | [SpiralQWQ/dev-log-tool](https://github.com/SpiralQWQ/dev-log-tool) | [Spiral_QWQ/dev-log-tool](https://gitee.com/Spiral_QWQ/dev-log-tool) | 日志模板、量化数据采集脚本、工作流 |

两个仓库独立发布但设计为配套使用。部署 model-federation 后，建议同时拉取 dev-log-tool 获取完整日志工作流。

---

## ❓ 常见问题

<details>
<summary><b>Q: 可以只用 Qwen 不用 GLM 吗？</b></summary>
可以。不配置 <code>GLM_API_KEY</code> 即可。系统自动降级为 DS + Qwen 双引擎，日志会记录降级原因。
</details>

<details>
<summary><b>Q: 三方协同会增加多久等待时间？</b></summary>
通常 10-30 秒，取决于任务复杂度。简单问题自动走快速通道跳过协同。
</details>

<details>
<summary><b>Q: 日志文件在哪？占空间吗？</b></summary>
项目根目录下的 <code>./模型协同日志/</code>。每份约 1-2 KB，1000 份约 2 MB。目录自动创建且被 git 忽略。
</details>

<details>
<summary><b>Q: 能绕过通行证锁吗？</b></summary>
不能。<code>Edit</code>/<code>Write</code> 操作被 PreToolUse Hook 拦截。<code>git commit</code> 被 pre-commit Hook 拦截。Bash 重定向写入会被 commit Hook 兜底捕获。
</details>

<details>
<summary><b>Q: GLM 质检门禁是什么？</b></summary>
每次直写（配置文件修改、CLAUDE.md 变更等）必须先通过 GLM 质检评分。评分 ≥ 9.8 才能落地执行，确保每一行产出都经过第三方审查。
</details>

<details>
<summary><b>Q: 哪些 spec 文件对应哪些场景？</b></summary>
<code>CLAUDE.template.md</code> 里的 JIT 路由表把 11 个场景（协同/审查/视觉/生图/DashScope/GLM/OpenCode/日志/采集/计费/审计）映射到 <code>spec/*.md</code>。只有触发词出现时才读取对应 spec。
</details>

---

## 📜 变更日志

完整版本历史见 [CHANGELOG_zh.md](CHANGELOG_zh.md)。

---

## 🤝 参与贡献

发现 Bug？有功能想法？提 Issue 或 PR。报告 Bug 时请包含：

- 操作系统和 Python 版本
- 准确的错误信息
- 复现步骤

欢迎 PR——尤其需要：
- 更多模型供应商接入
- Linux/macOS 通行证锁适配
- 安全加固

详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 📄 开源协议

[MIT](LICENSE) © Spiral

---

## 💛 支持一下

如果这个项目帮到过你，可以请我喝杯咖啡 ☕。打赏全凭心意，不打赏也完全没关系——项目永远免费开源。做开源这么久，每一份小小的支持都能让我高兴很久。

<p align="center">
  <img src="assets/donate_wechat.jpg" alt="微信收款" width="200">
  <img src="assets/donate_alipay.jpg" alt="支付宝收款" width="200">
</p>

<p align="center"><i>能一路读到这里的你，谢谢。🙏</i></p>
