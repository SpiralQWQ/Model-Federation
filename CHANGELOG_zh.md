# 更新日志

本文件记录 [Model Federation](https://github.com/SpiralQWQ/model-federation) 的所有重要变更。

格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [7.2] - 2026-08-13

### 修复
- **dashscope_router.py 原生 API 参数路由**：`_call_dashscope_native` 原本按模型名字符串（`"t2i" in model`）判断任务参数，对 `wan2.7-image-pro` 恒为假 —— `--size` / `--n` / `--seed` 被悄悄丢弃。现改为按 `task_type`（`image_gen` / `video_gen_t2v` / `video_gen_i2v`）路由。
- **dashscope_router.py 异步任务查询端点**：`get_dashscope_result` 原本拼成 `/services/aigc/text2image/image-synthesis/{task_id}`，已修正为通用 `GET /api/v1/tasks/{task_id}`。
- **dashscope_router.py 开箱即用**：模块级 `QWEN_API_KEY` 检查导致无 Key 时连 `--list`/帮助都直接退出；现检查下沉到调用层，无 Key 时列出模型与帮助正常可用，真实调用返回明确错误。

### 新增
- **MIT LICENSE 文件**（© 2026 Spiral），与 README 声明一致。
- **5 个新 spec 文件**，补全 JIT 路由表至 11 个：`data_toolchain.md`、`dual_engine.md`、`glm_routing.md`、`image_gen.md`、`opencode_routing.md`。
- **CONTRIBUTING.md 与 SECURITY.md** —— 开源贡献与漏洞披露规范。
- **GitHub Actions CI**（`.github/workflows/ci.yml`）—— 每次 push/PR 自动做 Python 语法编译 + 模板 JSON 校验 + spec 链接检查。
- **vision_analyzer.py 后端文档化**：模块 docstring 完整说明 qwen / gemini / glm / openai / parallel / auto 六种模式。

### 变更
- **README.md / README_zh.md 全面重写**：目录、徽章、7 步快速开始、配置参考、11-spec 项目结构、中英一致。
- **版本统一为 V7.2**：README、`CLAUDE.template.md`、更新日志此前不一致（README 7.1 vs 模板 7.0）。
- **占位符规范统一为 `<YOUR_*>`**（如 `<YOUR_WORKSPACE>`、`<YOUR_EDGE_PATH>`），并写明"替换所有占位符"的开箱即用步骤。
- **settings.template.json / mcp.template.json 清理**：移除个人条目（agentmemory hooks、RTK、codegraph、混元、硅基流动、本地 docx 路径）—— 现在是最纯净的开源模板。
- **封面图** `cover_seedream.png`（6.4 MB）→ `cover_seedream.jpg`（273 KB）。
- **.gitignore 扩充**：新增 `.env` / `.venv/` / `venv/`。

### 安全
- 全仓 + git 历史敏感信息扫描（API Key、Token、绝对路径、邮箱、私钥）：**0 泄露**。
- 所有 API Key 保持环境变量驱动；协同日志与通行证持续被 git 忽略。

## [7.1] - 2026-07-19

### 变更
- **全部 6 个 spec 文件管线化**：collaboration / code_review / superpowers / vision_rules / log_templates / billing_rules 全部补全 Phase 2→3→4 管线格式 + 质检门禁（Qwen+GLM ≥9.5）。
- **billing_rules.md 升级**：新增会话 Token 累计表 + 日志头部集成格式 + 自动触发说明。
- **log_templates.md 聚焦**：从"程序员日志+协同日志"混合 → 专精协同日志模板（含 Token 计费行要求）。
- **code_review.md 重写**：旧专用清单 → 通用 5 维度审查管线。
- **dev-log-tool 联动**：两个仓库 spec 格式统一，billing_rules 可供程序员日志跨仓库引用。

## [7.0] - 2026-07-18

### 变更
- **架构重构**：627 行单体模板 → ~140 行核心规则 + JIT 路由表 + `spec/` 模块化目录。

### 新增
- **GLM 质检门禁**：文件直写前必须经 GLM 9.8+ 质检评分通过，确保每一行产出经第三方审查。
- **量化数据采集**：ActivityWatch + onefetch + git 提交统计自动归档。
- **密钥遮蔽铁律**：日志中所有 API Key / Token / 密码自动 `***` 打码。
- **三方配置一致性检查**：CLAUDE.md / 记忆规则 / spec 模板三方对齐校验。

## [6.0] - 2026-06-22

### 新增
- **通行证锁**：物理文件系统拦截 Edit/Write/git-commit。
- **Gemini 3.5 Flash**：确认部署，四方会诊专用。
- **防作弊原码透传**：强制传递真实源码，禁止提纲式概括。
- **技术仲裁权**：DeepSeek 评判 Qwen/GLM 输出，公开驳回错误建议。
- **三步检查点**：杜绝长任务中跳过协同。

### 变更
- **开源发布**：完整模板包，零硬编码 Key，零路径泄露。

## [5.x] - 2026-06-21—2026-06-22

### 新增
- 双路由脚本 (Qwen + GLM)，覆盖 14 种模型。
- 自主意图嗅探器取代关键词匹配。
- 串行三方管线 (DS→Qwen→GLM→DS)。

### 变更
- 物理日志铁律 (Log = Truth)。
