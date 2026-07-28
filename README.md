# 制造业 Agent Skills（中文核心集）

面向国内离散/流程制造现场的 **Cursor / Claude Code** Agent Skills：排产、PMC（计划物料）、QMS（质量体系）、精益改善。

- 仓库：https://github.com/ShiChen872/manufacturing-agent-skills-zh
- 协议：MIT
- 语言：中文为主，关键术语附英文对照（见 [references/term-glossary.md](references/term-glossary.md)）

## 包含的 Skills（首批 14）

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

## 安装

### Cursor

将需要的 skill 目录复制到项目或用户 skills 路径，例如：

```bash
git clone https://github.com/ShiChen872/manufacturing-agent-skills-zh.git
cp -R manufacturing-agent-skills-zh/skills/mfg-oee-analysis ~/.cursor/skills/
# 或复制到当前仓库 .cursor/skills/
```

### Claude Code

```bash
git clone https://github.com/ShiChen872/manufacturing-agent-skills-zh.git
cp -R manufacturing-agent-skills-zh/skills/<skill-id> ~/.claude/skills/
```

也可一次性复制全部：

```bash
cp -R manufacturing-agent-skills-zh/skills/* ~/.claude/skills/
```

## 与半导体清单合用

| 用途 | 用哪套 |
|------|--------|
| Word/Excel/PPT/PDF、代码调试、PRD、调研 | 半导体清单中的通用 Skills |
| 排产、欠料、OEE、APQP/PPAP/8D、VSM | **本仓库** |

## 改造原则

1. **重写而非机翻**：触发语与模板用国内现场话术（欠料、插单、客诉 8D 等）。
2. **保留国际方法论骨架**：公式与阶段结构保持可审计。
3. **合规**：见 [NOTICE.md](NOTICE.md)。

## 索引

见 [catalog/skills-index.csv](catalog/skills-index.csv)。
