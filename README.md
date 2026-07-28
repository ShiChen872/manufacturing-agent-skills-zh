# 制造业 Agent Skills（中文核心集）

面向国内离散/流程制造现场的 **Cursor / Claude Code** Agent Skills：排产、PMC、QMS、精益、安环、成本、PLM 变更。

- 仓库：https://github.com/ShiChen872/manufacturing-agent-skills-zh
- 协议：MIT
- 语言：中文为主，关键术语附英文对照（见 [references/term-glossary.md](references/term-glossary.md)）
- 当前：**B1 14 条 + B2 13 条 = 27 条**

## Skills 一览

### B1 制造执行 / PMC / QMS / 精益（14）

| Skill | 能力 | 典型岗位 |
|-------|------|----------|
| `mfg-oee-analysis` | OEE 分解与六大损失 | 产线主管 / 设备 |
| `mfg-production-planning` | MPS / MRP / 产能计划层级 | PMC / 计划员 |
| `mfg-production-scheduling` | 有限产能排程、换型、瓶颈（DBR） | 排程员 / 车间 |
| `mfg-inventory-safety-stock` | 安全库存、EOQ、补货 | 物料计划 / 仓储 |
| `mfg-supplier-scorecard` | 供应商记分卡 | 采购 / SQE |
| `qms-apqp` | APQP 五阶段策划 | 质量 / 项目质量 |
| `qms-ppap` | PPAP 提交包 | 质量 / SQE |
| `qms-pfmea` | 过程 FMEA | 工艺质量 |
| `qms-dfmea` | 设计 FMEA | 研发质量 |
| `qms-control-plan` | 控制计划 | 质量 / 工艺 |
| `qms-spc` | SPC 控制图与判异 | 质量 / 工艺 |
| `qms-8d` | 8D 与 5Why | 质量 / 客诉 |
| `lean-vsm` | 价值流图 | 精益 / 工艺 |
| `lean-smed-changeover` | SMED 换型优化 | 精益 / 产线 |

### B2 安环 / 成本 / PLM / 设备 / 体系补强（13）

| Skill | 能力 | 典型岗位 |
|-------|------|----------|
| `ehs-job-safety-analysis` | 作业危害分析 JSA | EHS / 班组长 |
| `ehs-management-of-change` | 变更安全管理 MOC | EHS / 工艺 |
| `cost-standard-costing` | 标准成本与差异分析 | 财务 / PMC |
| `plm-bom-structure` | BOM 结构化与齐套 | 工艺 / PMC / 研发 |
| `plm-ecn-ecr` | 工程变更 ECR/ECN | 研发 / 项目 |
| `qms-cost-of-quality` | 质量成本 COQ | 质量 / 财务 |
| `mfg-tpm-autonomous` | TPM 自主维护与点检 | 设备 / 产线 |
| `mfg-maintenance-planning` | 维护计划与生产协同 | 设备 / 计划 |
| `mfg-kanban-pull` | 看板拉动系统设计 | 精益 / 物料 |
| `mfg-demand-forecast` | 需求预测与准确度 | PMC / 销售计划 |
| `qms-iatf-internal-audit` | IATF 16949 内审 | 体系质量 |
| `qms-ncr-car` | NCR 与纠正措施 CAR | 质量 / IQC |
| `lean-5s-audit` | 5S 审核与改善 | 精益 / 车间 |

## 安装

### Cursor

```bash
git clone https://github.com/ShiChen872/manufacturing-agent-skills-zh.git
cp -R manufacturing-agent-skills-zh/skills/mfg-oee-analysis ~/.cursor/skills/
# 或复制全部
cp -R manufacturing-agent-skills-zh/skills/* ~/.cursor/skills/
```

### Claude Code

```bash
cp -R manufacturing-agent-skills-zh/skills/* ~/.claude/skills/
```

## 与半导体清单合用

| 用途 | 用哪套 |
|------|--------|
| Word/Excel/PPT/PDF、代码调试、PRD、调研 | 半导体清单中的通用 Skills |
| 排产、欠料、OEE、QMS、安环、BOM/变更、成本 | **本仓库** |

## 索引与候选

- 已发布索引：[catalog/skills-index.csv](catalog/skills-index.csv)
- 扩大候选池（审核用）：[catalog/candidate-pool.md](catalog/candidate-pool.md)

## 改造原则

1. **重写而非机翻**  
2. **保留国际方法论骨架**  
3. **合规**：见 [NOTICE.md](NOTICE.md)
