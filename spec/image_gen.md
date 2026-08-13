# 生图 / 生视频管线 — 管线阶段

> **所属管线**：Phase 2（执行）→ Phase 3（质检）
> **触发方式**：JIT 路由 → "生图/生视频"场景（触发词: 生成/画图/做图/做视频）
> **用途**：图像/视频生成通道与模型推荐
> **质量门禁**：Qwen + GLM 各自独立审查，均 ≥9.5 方通过

---

## 本仓库内置通道

| 任务 | 模型 | 脚本 | 计费 |
|------|------|------|------|
| 文生图 | `wan2.7-image-pro` | `dashscope_router.py image_gen` | 百炼按量 |
| 文生视频 | 未开通（占位） | `dashscope_router.py video_gen_t2v` | 见下方降级 |
| 图生视频 | 未开通（占位） | `dashscope_router.py video_gen_i2v` | 见下方降级 |

> 视频生成当前 Key 未开通时，脚本会标注 `unavailable` 并提示改用第三方通道。

## 调用方式

```bash
# 文生图（原生 DashScope 异步 API，提交后返回 task_id）
python ~/.claude/scripts/dashscope_router.py image_gen "赛博朋克城市夜景" --size 1024*1024 --compare

# 展示跨平台模型对比（Wan2.7 / Seedream / Flux / GPT Img2）
python ~/.claude/scripts/dashscope_router.py image_gen "prompt" --compare
```

**参数**：`--size <WxH>`（默认 1024*1024）· `--n <数量>` · `--seed <int>` · `--compare`

## 第三方备用通道（可选）

视频生成 / 更高质量图像可接 suitui-ai（`XSKILL_API_KEY` 环境变量），模型如 Seedance / Hailuo。本仓库不内置其调用脚本，仅作为补充通道说明。

## 模型推荐优先级

| 场景 | 推荐 | 理由 |
|------|------|------|
| 日常生图（内置） | 百炼 `wan2.7-image-pro` | 开箱即用，中文语义强 |
| 中文文字渲染 | 百炼 `wan2.7-image-pro` | 中文支持好 |
| 日常视频（第三方） | Seedance / Hailuo | 需 suitui-ai 积分 |
| 最高画质（第三方） | Seedream | 画质天花板 |

---
## 质检门禁（Phase 3 — Qwen + GLM 各自独立审查，均≥9.5 方通过）

### 检查项细则

| 检查项 | 具体判定标准 | Qwen 评分 | GLM 评分 |
|--------|------------|:---------:|:--------:|
| 通道选型正确 | 生图→image_gen，生视频→video_gen 或第三方。错选 → 扣 4 分 | /10 | /10 |
| 异步任务已跟踪 | 原生 API 返回 task_id 后按 `get_dashscope_result` 查询结果。只提交不查 → 扣 3 分 | /10 | /10 |
| 占位提示 | 视频通道未开通时给出明确降级提示，不假装成功。遗漏 → 扣 3 分 | /10 | /10 |

### 通过条件

```
Qwen 评分 ≥ 9.5 AND GLM 评分 ≥ 9.5 → [质检] 裁决: 通过
Qwen 评分 < 9.5 OR GLM 评分 < 9.5 → [质检] 裁决: 返工（标注扣分项）
```
