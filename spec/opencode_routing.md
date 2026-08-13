# OpenCode 模型路由 — 参考策略

> **所属管线**：Phase 2（执行）→ Phase 3（质检）
> **触发方式**：JIT 路由 → "OpenCode"场景（触发词: opencode）
> **用途**：OpenCode 环境的模型选型参考。OpenCode 是独立于 Claude Code 的另一套 CLI 环境，本仓库不捆绑 OpenCode 路由器脚本，本节仅提供选型策略。
> **质量门禁**：Qwen + GLM 各自独立审查，均 ≥9.5 方通过

---

## 说明

本仓库的 `dashscope_router.py` / `glm_router.py` 可独立运行，天然适用于任何 CLI 环境（含 OpenCode）。若在 OpenCode 中使用，直接复用本仓库脚本 + 对应环境变量即可，无需额外部署。

## 供应商与套餐（参考）

| 供应商 | 说明 |
|--------|------|
| `opencode-go` | 订阅套餐（$10/月），有额度限制，模型 ID 前缀 `opencode-go/` |
| `opencode-zen` | 按量付费，含免费模型，模型 ID 前缀 `opencode/` |
| `deepseek` | 官方直连 |
| `google` | Gemini 系列 |
| `zhipuai` | GLM 系列 |
| `alibaba-cn` | 通义千问系列（注意是 `alibaba-cn`，非 `alibaba`） |
| `minimax-cn` | MiniMax 系列 |
| `siliconflow-cn` | 硅基流动 |
| `moonshotai-cn` | Kimi 系列 |

## 选型原则

1. 订阅套餐 > 免费额度 > 按量扣费
2. 用新不用旧
3. 性价比优先

## 模型分工（参考）

| 场景 | 推荐模型 |
|------|---------|
| 代码生成/重构 | Qwen3 Coder Plus 或 Kimi |
| 深度推理/架构 | GLM-5.2 或 GLM-4.7 |
| 语义审查 | GLM-4.5-Air（赠送额度） |

## 超时与熔断

- TimeoutError 后立即重试，最多 3 次
- 3 次均失败 → 允许降级时切换通道
- API Key 一律走环境变量，严禁硬编码

---
## 质检门禁（Phase 3 — Qwen + GLM 各自独立审查，均≥9.5 方通过）

### 检查项细则

| 检查项 | 具体判定标准 | Qwen 评分 | GLM 评分 |
|--------|------------|:---------:|:--------:|
| 选型符合优先级 | 订阅 > 免费 > 按量，性价比优先。乱选 → 扣 4 分 | /10 | /10 |
| 无硬编码 Key | OpenCode 相关配置无明文密钥。发现 → 扣 5 分 | /10 | /10 |
| 熔断规则遵循 | 重试 ≤3 次，失败可降级。死循环重试 → 扣 3 分 | /10 | /10 |

### 通过条件

```
Qwen 评分 ≥ 9.5 AND GLM 评分 ≥ 9.5 → [质检] 裁决: 通过
Qwen 评分 < 9.5 OR GLM 评分 < 9.5 → [质检] 裁决: 返工（标注扣分项）
```
