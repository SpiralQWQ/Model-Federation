# 数据采集工具链 — 管线阶段

> **所属管线**：Phase 2（执行）→ Phase 3（质检）→ Phase 4（交付）
> **入口条件**：触发「量化数据采集」场景（CLAUDE.template.md「量化数据采集 V7.0」章节）
> **用途**：量化数据采集脚本、数据源与敏感词过滤规则说明
> **质量门禁**：Qwen + GLM 各自独立审查，均 ≥9.5 方通过

---

## 数据源与采集管线

完整采集管线由 **companion repo** `dev-log-tool` 提供，本仓库不重复实现。部署后执行其 `collect/collect_daily_data.ps1`：

| 数据源 | 采集方式 | 产出字段 |
|--------|---------|----------|
| ActivityWatch (localhost:5600) | API `/buckets/` | 编码/浏览/终端等分类时长 |
| onefetch | `--output json` | 语言分布/代码行数/文件数/作者数 |
| git log | `--after --numstat` | 今日提交数/增减文件数 |
| PSReadLine 历史 | 时间段采样+双过滤 | 已脱敏命令列表 |

## 执行步骤

1. **运行采集**：`collect_daily_data.ps1 -AllRepos` → 输出 `daily_data_YYYYMMDD.json`
2. **验证完整性**：确认 ActivityWatch + onefetch + git log 三数据源均有数据
3. **敏感词过滤**：按 `sensitive_patterns.json` 规则过滤（API Key / Token / 密码 / JWT / 环境变量）
4. **日志融合**：按 `log_templates.md` 将量化数据填入日志头部

## 关键规则

- 输出 JSON 归档到 `daily_data/`，7 天自动清理（由 dev-log-tool 管理）
- 采集前必须确认 ActivityWatch 已启动，缺失数据源要如实标注
- 敏感信息必须 `***` 打码后才可归档（密钥遮蔽铁律）

> 详细配置见 `dev-log-tool` 仓库 README 及其 `spec/log_templates.md`。

---
## 质检门禁（Phase 3 — Qwen + GLM 各自独立审查，均≥9.5 方通过）

### 检查项细则

| 检查项 | 具体判定标准 | Qwen 评分 | GLM 评分 |
|--------|------------|:---------:|:--------:|
| 采集已执行 | daily_data JSON 已生成且非空。未执行 → 扣 5 分 | /10 | /10 |
| 三数据源完整 | ActivityWatch + onefetch + git log 均有数据。缺源 → 扣 3 分 | /10 | /10 |
| 敏感词已过滤 | JSON 内无明文 API Key/Token/密码。发现明文 → 扣 5 分 | /10 | /10 |

### 通过条件

```
Qwen 评分 ≥ 9.5 AND GLM 评分 ≥ 9.5 → [质检] 裁决: 通过
Qwen 评分 < 9.5 OR GLM 评分 < 9.5 → [质检] 裁决: 返工（标注扣分项）
```
