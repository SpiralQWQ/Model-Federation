# Superpowers 技能清单 — 管线阶段

> **所属管线**：Phase 2（执行）
> **触发方式**：JIT 路由 → "Superpowers"场景（触发词: 超能力/唤醒/执行计划/写测试）
> **用途**：场景与对应技能表，禁止跳过 Skill 工具
> **质量门禁**：交付前通过独立质量校验

---

## 场景与对应技能

| 场景 | 必须调用的技能 |
|------|--------------|
| 开始任何新功能/创意 | `brainstorming` |
| 写多步骤实施计划 | `writing-plans` |
| 执行实施计划 | `executing-plans` 或 `subagent-driven-development` |
| 遇到 bug | `systematic-debugging` |
| 声称完成 | `verification-before-completion` |
| 提交代码前 | `requesting-code-review` |
| 收到代码审查反馈 | `receiving-code-review` |

## 自检规则

每次回复前检查当前任务是否匹配上述场景 → 匹配则必须先调用 Skill 工具激活对应 superpowers 技能，再继续。在准备开始写代码或调试前，必须先输出 `<skill_check>` 标签。

## 禁止

跳过 superpowers 技能直接用原生命令替代。

---
## 质量校验

交付前按下列检查项逐项校验，任一不满足即返工直至通过。

| 检查项 | 判定标准 |
|--------|---------|
| 技能匹配正确 | 场景对应技能已调用（brainstorming/writing-plans 等），未调用或错调视为不合格 |
| `<skill_check>` 已输出 | 编写代码前已输出 `<skill_check>` 标签，直接写代码无标签视为不合格 |
| 未跳过 Skill 工具 | 未用原生命令替代 Skill 工具 |
