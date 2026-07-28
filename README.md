# 制造业 Agent Skills（中文核心集）

面向国内离散/流程制造现场的 **Cursor / Claude Code** Agent Skills：排产、PMC、QMS、精益、安环、成本、PLM、仓储供应链、Odoo。

- 仓库：https://github.com/ShiChen872/manufacturing-agent-skills-zh
- 协议：MIT
- 语言：中文为主，关键术语附英文对照；**易歧义术语**见 [references/term-glossary.md](references/term-glossary.md) 文末补注
- 当前：**B1 14 + B2 13 + B3 13 + B4 12 = 52 条**

## Skills 一览

### B1 制造执行 / PMC / QMS / 精益（14）

| Skill | 能力 | 典型岗位 |
|-------|------|----------|
| `mfg-oee-analysis` | OEE 分解与六大损失 | 产线主管 / 设备 |
| `mfg-production-planning` | MPS / MRP / 产能计划层级 | PMC / 计划员 |
| `mfg-production-scheduling` | 有限产能排程、换型、瓶颈（DBR） | 排程员 / 车间 |
| `mfg-inventory-safety-stock` | 安全库存、EOQ、补货 | 物料计划 / 仓储 |
| `mfg-supplier-scorecard` | 供应商记分卡（评分卡） | 采购 / SQE |
| `qms-apqp` | APQP 五阶段策划（量产开始前） | 质量 / 项目质量 |
| `qms-ppap` | PPAP 提交包 | 质量 / SQE |
| `qms-pfmea` | 过程 FMEA | 工艺质量 |
| `qms-dfmea` | 设计 FMEA | 研发质量 |
| `qms-control-plan` | 控制计划 | 质量 / 工艺 |
| `qms-spc` | SPC 控制图与判异 | 质量 / 工艺 |
| `qms-8d` | 8D / 八步法与 5Why | 质量 / 客诉 |
| `lean-vsm` | 价值流图 | 精益 / 工艺 |
| `lean-smed-changeover` | SMED 换型优化 | 精益 / 产线 |

### B2 安环 / 成本 / PLM / 设备 / 体系补强（13）

| Skill | 能力 | 典型岗位 |
|-------|------|----------|
| `ehs-job-safety-analysis` | 作业危害分析 JSA | EHS / 班组长 |
| `ehs-management-of-change` | 变更安全管理 MOC（≠工程变更） | EHS / 工艺 |
| `cost-standard-costing` | 标准成本与差异分析 | 财务 / PMC |
| `plm-bom-structure` | BOM 结构化与齐套 | 工艺 / PMC / 研发 |
| `plm-ecn-ecr` | 工程变更 ECR/ECN | 研发 / 项目 |
| `qms-cost-of-quality` | 质量成本 COQ | 质量 / 财务 |
| `mfg-tpm-autonomous` | TPM 自主维护与点检 | 设备 / 产线 |
| `mfg-maintenance-planning` | 维护计划与生产协同 | 设备 / 计划 |
| `mfg-kanban-pull` | 看板拉动（含双箱/水蜘蛛） | 精益 / 物料 |
| `mfg-demand-forecast` | 需求预测与准确度（含 FVA） | PMC / 销售计划 |
| `qms-iatf-internal-audit` | IATF 16949 内审 | 体系质量 |
| `qms-ncr-car` | NCR 开单与 CAR 纠正闭环 | 质量 / IQC |
| `lean-5s-audit` | 5S / 五常法 / 6S 审核 | 精益 / 车间 |

### B3 产能 / MSA / 处置 / 仓储供应链 / Odoo / 六西格玛（13）

| Skill | 能力 | 典型岗位 |
|-------|------|----------|
| `mfg-capacity-planning` | 产能规划与负荷平衡 | PMC / 计划 |
| `qms-msa-gage-rr` | MSA / 量具 R&R | 质量 / 计量 |
| `qms-nonconformance-disposition` | 不合格品 MRB 处置（让步/特采） | 质量 / MRB |
| `lean-six-sigma-dmaic` | 精益六西格玛 DMAIC | 精益 / 质量 |
| `mfg-energy-benchmark` | 工厂能耗对标与改善 | 能源 / 设备 |
| `mfg-supply-chain-risk` | 供应链风险审计 | 采购 / 供应链 |
| `mfg-warehouse-ops` | 仓储运营与库位盘点 | 仓储 / 物流 |
| `odoo-manufacturing-advisor` | Odoo 制造模块顾问 | IT / PMC |
| `qms-doe` | 试验设计 DOE 入门 | 质量 / 工艺 |
| `qms-fishbone-is-is-not` | 鱼骨图 +「是与不是」问题界定 | 质量 |
| `eng-lessons-learned` | 项目经验教训库 | 项目 / 研发 |
| `mfg-bullwhip-demand` | 订单波动放大（牛鞭/长鞭效应） | PMC / 供应链 |
| `odoo-inventory-purchase` | Odoo 库存与采购流程 | IT / 采购 / 仓储 |

### B4 预测维护 / TOC / 能力指数 / 战略与 Odoo 补强（12）

| Skill | 能力 | 典型岗位 |
|-------|------|----------|
| `mfg-predictive-maintenance` | 预测性维护（P-F / 状态监测） | 设备 / 工程 |
| `lean-toc-bottleneck` | 约束理论 TOC 与瓶颈管理 | 精益 / 计划 |
| `eng-change-impact` | 工程变更影响分析 | 研发 / 项目 |
| `eng-mbse-architecture` | MBSE 系统架构要点 | 系统工程 / 研发 |
| `biz-supply-chain-strategy` | 供应链战略框架 | 供应链 / 经营 |
| `biz-value-chain` | 波特价值链（制造） | 经营 / 精益 |
| `qms-capability-cpk` | 过程能力 Cp/Cpk | 质量 / 工艺 |
| `mfg-eoq-lot-sizing` | EOQ 与生产批量 | 采购 / PMC |
| `qms-5why` | 5Why 根因专篇 | 质量 |
| `qms-layered-process-audit` | 分层过程审核 LPA | 质量 / 生产 |
| `odoo-accounting-mfg` | Odoo 制造会计与存货成本 | 财务 / IT |
| `odoo-edi-supply` | Odoo EDI 供应协同 | IT / 供应链 |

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
| 排产、欠料、OEE、QMS、安环、BOM/变更、成本、仓储、Odoo | **本仓库** |

**整合清单（去重 + 中文交互评级 + 岗位指南）**  
本地：`/Users/stonedual/AI-Workspace/03_Cursor/半导体与制造业Agent技能整合清单-20260728.xlsx`  
说明：[catalog/integration-with-semiconductor.md](catalog/integration-with-semiconductor.md)

注意：半导体原表「功能描述」多为中文，但上游 `SKILL.md` 正文/触发语大多仍是英文；制造现场中文交互请优先本仓库。

## 索引与候选

- 已发布索引：[catalog/skills-index.csv](catalog/skills-index.csv)
- 与半导体整合说明：[catalog/integration-with-semiconductor.md](catalog/integration-with-semiconductor.md)
- R1 候选池：[catalog/candidate-pool.md](catalog/candidate-pool.md)
- R2 候选池（B3 已通过）：[catalog/candidate-pool-r2.md](catalog/candidate-pool-r2.md)
- R3/B4 补完说明：[catalog/candidate-pool-r3.md](catalog/candidate-pool-r3.md)

## 改造原则

1. **重写而非机翻**  
2. **保留国际方法论骨架**  
3. **合规**：见 [NOTICE.md](NOTICE.md)
