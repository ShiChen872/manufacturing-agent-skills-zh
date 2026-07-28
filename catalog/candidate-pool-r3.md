# 候选池第三轮（R3）→ 已写入 B4

生成时间：2026-07-28  
来源：英文清单（53）中尚未中文化的独特能力 + R2 暂缓 2 条。

## 本轮结论

- 建议并已中文化 **B4：12 条**
- 当前中文库：**52 条**（B1+B2+B3+B4）
- 明确不纳入（非通用制造方法 / 与现库重复过高）：
  - `tw-manufacturing`（台湾产业结构综述）
  - 与已有中文 skill 同质的英文重复源（如多家 OEE/APQP/FMEA 平行实现）
  - `odoo-hr-payroll` / `odoo-sales-crm`（偏人事与销售 CRM，非制造核心）

## B4 清单

| 优先级 | skill_id | 标题 | 说明 |
|--------|----------|------|------|
| P0 | `mfg-predictive-maintenance` | 预测性维护 | 英文清单缺口 |
| P0 | `lean-toc-bottleneck` | TOC 瓶颈管理 | 扩展 DBR |
| P0 | `qms-capability-cpk` | 过程能力 Cp/Cpk | SPC 配套专篇 |
| P0 | `eng-change-impact` | 变更影响分析 | ECR 配套 |
| P1 | `eng-mbse-architecture` | MBSE 架构 | 原 R2 暂缓 → 已补 |
| P1 | `biz-supply-chain-strategy` | 供应链战略 | 原 R2 暂缓 → 已补 |
| P1 | `biz-value-chain` | 价值链 | 战略层 |
| P1 | `mfg-eoq-lot-sizing` | EOQ/生产批量 | 库存 skill 的批量专篇 |
| P1 | `qms-5why` | 5Why 专篇 | 与 8D 分工 |
| P1 | `qms-layered-process-audit` | LPA 分层审核 | 现场高频 |
| P2 | `odoo-accounting-mfg` | Odoo 制造会计 | ERP 补强 |
| P2 | `odoo-edi-supply` | Odoo EDI | 主机厂对接 |

## 覆盖说明

相对英文 53 条清单：制造方法论类核心能力已基本落入中文库；剩余多为同源重复实现或非制造核心办公模块。
