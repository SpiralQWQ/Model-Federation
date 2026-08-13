# 双引擎协同（DeepSeek + 百炼 DashScope）— 管线阶段

> **所属管线**：Phase 2（执行）→ Phase 3（质检）
> **触发方式**：JIT 路由 → "百炼/DashScope/双引擎"场景（触发词: 百炼/DashScope/双引擎）
> **用途**：DeepSeek 决策脑 + 百炼 DashScope 领域专家协同路由
> **质量门禁**：Qwen + GLM 各自独立审查，均 ≥9.5 方通过

---

## 核心原则

DeepSeek 是「决策脑」，百炼 DashScope 是「领域专家」。所有任务走 **拆解 → 专家执行 → 二次评估** 闭环，调用后必须落盘物理日志（Log = Truth）。

## 模型路由规则（对应 `scripts/dashscope_router.py`）

| 任务类型 | 百炼模型 | 上下文 | 触发条件 |
|---------|---------|--------|---------|
| 推理 / decision | `qwen-max` | 32K | 复杂推理、数学推演、架构设计、策略决策 |
| 代码 / code_review | `qwen3-coder-plus` | 128K | 代码生成、重构、Bug 修复、单元测试 |
| 长文本 | `qwen-long` | 10M | 千万字长文本、跨文档分析 |
| 视频理解 | `qwen3-vl-plus` | 多模态 | 视频内容理解、监控分析 |
| 图片分析 | `qwen-vl-max` | 多模态 | 默认图片分析、图表理解、OCR |
| 图像生成 | `wan2.7-image-pro` | N/A | 文生图（原生 DashScope 异步 API） |

> 模型名以脚本 `MODEL_REGISTRY` 为准，禁止硬编码猜测模型名。API Key 一律从环境变量 `QWEN_API_KEY` 读取。

## 调用方式

```bash
python ~/.claude/scripts/dashscope_router.py <task_type> "<prompt>" [options]

# 示例
python ~/.claude/scripts/dashscope_router.py code "审查并重构这个函数"
python ~/.claude/scripts/dashscope_router.py long_text "总结" --files a.pdf b.docx
python ~/.claude/scripts/dashscope_router.py image_analysis --image photo.jpg "描述"
python ~/.claude/scripts/dashscope_router.py image_gen "赛博朋克城市" --size 1024*1024 --compare
```

**选项**：`--image <path|url>`（多模态）· `--files <paths>`（长文本）· `--size <WxH>` · `--compare`（跨平台对比）· `--role <角色>` · `--ticket-for <file>`（签发通行证）· `--prompt-file <path>`（超长 Prompt）

## 协同执行协议

1. DeepSeek 拆解任务 + 明确需要的百炼专家
2. 日志可见性：打印 `🔗 [双引擎协同] 调用百炼模型名`
3. 调用成功后自动落盘 `模型协同日志/` 物理日志
4. DeepSeek 二次评估百炼输出 → 输出 Token 消耗统计

## 模型选型规则

- 代码任务（>50 行或架构变更）→ `qwen3-coder-plus` + GLM 双审
- 长文本（3 文件以上）→ `qwen-long`
- 推理/决策（方案对比/风险评估）→ `qwen-max`

---
## 质检门禁（Phase 3 — Qwen + GLM 各自独立审查，均≥9.5 方通过）

### 检查项细则

| 检查项 | 具体判定标准 | Qwen 评分 | GLM 评分 |
|--------|------------|:---------:|:--------:|
| 模型选型正确 | 任务类型匹配对应模型（代码→qwen3-coder-plus，推理→qwen-max 等）。错选 → 扣 4 分 | /10 | /10 |
| 调用成功 | dashscope_router.py 返回有效响应，无超时/报错。报错未处理 → 扣 3 分 | /10 | /10 |
| Token 播报 | 调用后按 billing_rules.md 格式输出 Token 消耗。缺少 → 扣 2 分 | /10 | /10 |
| 无硬编码 Key | 代码中无明文 `QWEN_API_KEY`。发现 → 扣 5 分 | /10 | /10 |

### 通过条件

```
Qwen 评分 ≥ 9.5 AND GLM 评分 ≥ 9.5 → [质检] 裁决: 通过
Qwen 评分 < 9.5 OR GLM 评分 < 9.5 → [质检] 裁决: 返工（标注扣分项）
```
