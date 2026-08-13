# GLM 模型路由 — 管线阶段

> **所属管线**：Phase 2（执行）→ Phase 3（质检）
> **触发方式**：JIT 路由 → "GLM/智谱"场景（触发词: GLM/智谱）
> **用途**：智谱 AI GLM 作为第三引擎（语义与边界专家）的模型清单与调用方式
> **质量门禁**：Qwen + GLM 各自独立审查，均 ≥9.5 方通过

---

## 路由脚本与配置

- 脚本：`~/.claude/scripts/glm_router.py`
- API Key：环境变量 `GLM_API_KEY`（未配置时自动降级，允许 DS+Qwen 双引擎运行）
- 端点：`https://open.bigmodel.cn/api/paas/v4`

## 模型清单（对应 `scripts/glm_router.py` MODEL_REGISTRY）

| 任务类型 | 模型 | 上下文 | 计费 |
|---------|------|--------|------|
| 日常语义 / 长尾边界 | `glm-4.5-air` | 128K | 赠送额度内 |
| 复杂推理 / 逻辑校验 | `glm-4.7` | 128K | 按量扣费 |
| 快速响应 / 高并发 | `glm-4.7-flash` | 128K | 按量扣费 |
| 免费视觉理解 | `glm-4.6v-flash` | 多模态 | 免费模型 |

## 调用方式

```bash
python ~/.claude/scripts/glm_router.py <task_type> "<prompt>" [options]

# 示例
python ~/.claude/scripts/glm_router.py semantic "请对以下内容做语义一致性校验"
python ~/.claude/scripts/glm_router.py reasoning "复杂推理问题"
python ~/.claude/scripts/glm_router.py fast "快速审查"
python ~/.claude/scripts/glm_router.py vision --image photo.jpg "描述图片"
```

**选项**：`--image <path>`（vision 任务）· `--video-url <url>` · `--role <角色>` · `--ticket-for <file>`（签发通行证）· `--prompt-file <path>` · `--max-tokens <n>`

## 协同协议

1. GLM 作为独立质检方，与 Qwen 交叉验证（避免互相污染）
2. 调用成功后自动落盘 `模型协同日志/` 物理日志
3. 无 GLM_API_KEY 时打印降级警告，不崩溃

---
## 质检门禁（Phase 3 — Qwen + GLM 各自独立审查，均≥9.5 方通过）

### 检查项细则

| 检查项 | 具体判定标准 | Qwen 评分 | GLM 评分 |
|--------|------------|:---------:|:--------:|
| 模型选型正确 | 任务类型匹配对应 GLM 模型（日常→glm-4.5-air，推理→glm-4.7 等）。错选 → 扣 4 分 | /10 | /10 |
| 调用成功 | glm_router.py 返回有效响应。报错未处理 → 扣 3 分 | /10 | /10 |
| Token 播报 | 调用后按 billing_rules.md 格式输出 Token 消耗。缺少 → 扣 2 分 | /10 | /10 |

### 通过条件

```
Qwen 评分 ≥ 9.5 AND GLM 评分 ≥ 9.5 → [质检] 裁决: 通过
Qwen 评分 < 9.5 OR GLM 评分 < 9.5 → [质检] 裁决: 返工（标注扣分项）
```
