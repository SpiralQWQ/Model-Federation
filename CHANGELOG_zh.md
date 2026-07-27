# 更新日志

本文件记录 [Model Federation](https://github.com/SpiralQWQ/model-federation) 的所有重要变更。

## [7.1] — 2026-07-19

- **全部 6 个 spec 文件管线化**：collaboration / code_review / superpowers / vision_rules / log_templates / billing_rules 全部补全 Phase 2→3→4 管线格式 + 质检门禁（Qwen+GLM ≥9.5）
- **billing_rules.md 升级**：新增会话 Token 累计表 + 日志头部集成格式 + 自动触发说明
- **log_templates.md 聚焦**：从"程序员日志+协同日志"混合 → 专精协同日志模板（含 Token 计费行要求）
- **code_review.md 重写**：旧专用清单 → 通用 5 维度审查管线
- **[联动] [dev-log-tool](https://github.com/SpiralQWQ/dev-log-tool)**：两个仓库 spec 格式统一，billing_rules 可供程序员日志跨仓库引用

## [7.0] — 2026-07-18

- **架构重构**：627 行单体模板 → ~140 行核心规则 + JIT 路由表 + `spec/` 模块化目录（6 个规范文件）
- **GLM 质检门禁**：文件直写前必须经 GLM 9.8+ 质检评分通过
- **量化数据采集**：ActivityWatch + onefetch + git 提交统计自动归档
- **密钥遮蔽铁律**：日志中所有 API Key / Token / 密码自动 `***` 打码
- **三方配置一致性检查**：CLAUDE.md / 记忆规则 / spec 模板三方对齐校验

## [6.0] — 2026-06-22

- **通行证锁**：物理文件系统拦截 Edit/Write/git-commit
- **开源发布**：完整模板包，零硬编码 Key，零路径泄露
- **Gemini 3.5 Flash**：确认部署，四方会诊专用
- **防作弊原码透传**：强制传递真实源码，禁止提纲式概括
- **技术仲裁权**：DeepSeek 评判 Qwen/GLM 输出，公开驳回错误建议
- **三步检查点**：杜绝长任务中跳过协同

## [5.x] — 2026-06-21—2026-06-22

- 双路由脚本 (Qwen + GLM)，覆盖 14 种模型
- 物理日志铁律 (Log = Truth)
- 自主意图嗅探器取代关键词匹配
- 串行三方管线 (DS→Qwen→GLM→DS)
