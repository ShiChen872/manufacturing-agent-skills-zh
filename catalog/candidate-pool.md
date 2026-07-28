# 候选池（扩大 1-A）

生成时间：2026-07-28T11:26:23

策略：**先扩池并审核 → 通过后再中文化（2-C）**。

- 本池条数：15
- 建议进入 B2 中文化：13
- 已完成中文 B1：14

## 建议优先中文化（B2）

| skill_id | 标题 | 领域 | 优先级 | 来源 |
|----------|------|------|--------|------|
| `ehs-job-safety-analysis` | 作业危害分析JSA/JHA | EHS安环 | P0 | 原创中文提案 / — |
| `ehs-management-of-change` | 变更安全管理MOC | EHS安环 | P0 | 原创中文提案 / — |
| `cost-standard-costing` | 标准成本与差异分析 | 成本制造 | P0 | 原创中文提案 / — |
| `qms-cost-of-quality` | 质量成本COQ分析 | 成本制造 | P1 | 上游改编候选 / a5c-ai/babysitter |
| `plm-bom-structure` | BOM结构化与齐套检查 | PLM变更 | P0 | 原创中文提案 / — |
| `plm-ecn-ecr` | 工程变更ECR/ECN流程 | PLM变更 | P0 | 上游灵感+原创 / jherrodthomas/automotive-skills-suite |
| `mfg-tpm-autonomous` | TPM自主维护与点检 | 设备维护 | P1 | 原创中文提案 / — |
| `mfg-maintenance-planning` | 维护计划与生产协同 | 设备维护 | P1 | 上游改编候选 / a5c-ai/babysitter |
| `mfg-kanban-pull` | 看板拉动系统设计 | 计划物流 | P1 | 上游改编候选 / a5c-ai/babysitter |
| `mfg-demand-forecast` | 需求预测与准确度 | 计划物流 | P1 | 上游改编候选 / a5c-ai/babysitter |
| `qms-iatf-internal-audit` | IATF16949内部审核 | 质量体系 | P1 | 上游改编候选 / RBraga01/Quality-Engineering-Skills |
| `qms-ncr-car` | 不合格品NCR与纠正措施CAR | 质量体系 | P1 | 上游改编候选 / RBraga01/Quality-Engineering-Skills |
| `lean-5s-audit` | 5S审核与改善 | 现场精益 | P2 | 上游改编候选 / a5c-ai/babysitter |

## 暂不进 B2（P2 / 建议暂缓）

- `qms-nonconformance-disposition` — 不合格品评审与处置（质量体系）
- `mfg-energy-benchmark` — 工厂能耗对标与改善（能源）

## 审核方式

1. 打开 Excel「候选池」sheet，在「审核结论」填：通过 / 暂缓 / 淘汰
2. 或直接回复要中文化的 skill_id 列表
3. 确认后写入 `manufacturing-agent-skills-zh` 并 push
