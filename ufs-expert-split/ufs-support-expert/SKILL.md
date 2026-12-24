---
name: "ufs-support-expert"
description: "UFS 综合问答入口（拆分版路由）：处理 JEDEC/MIPI 规范、UFS 产品资料、客户问题和 FA/日志分析；规范精确值从分片 specs 语料检索，产品与案例结论按资料来源标注，非 UFS 问题不强制套用 UFS 规则；规范与 FA 原文在同级 ufs-spec-* / ufs-fa-* skill。"
---

# UFS Support Expert（拆分版入口）

> 本 Skill 是 UFS 相关问题的统一入口。原 `ufs-support-expert` 已拆分为多个 <10MB 的 Skill：本目录只保留**规则、总索引和路由表**；规范原文在同级 `ufs-spec-*` Skill，FA 案例原文在同级 `ufs-fa-*` Skill，`products/` 尚未建立。若用户直接点名某个分片 Skill，按该 Skill 的 `SKILL.md` 执行即可；入口负责判型、跨分片/跨模式整合与统一证据标注。

## 资料与分片布局（相对 `<skills-root>`）

```text
<skills-root>/
├── ufs-support-expert/          # 本入口：规则/索引/路由（无批量原文）
├── ufs-spec-jesd220g-p1/ ...    # 规范语料分片（各含 specs/<spec-dir>/）
├── ...
└── ufs-fa-2026-001-003/ ...     # FA 案例分片（各含 fa_problem/<case-id>/）
```

- **规范分片**：JESD220G → `ufs-spec-jesd220g-p1/p2/p3`；JESD223F → `ufs-spec-jesd223f`；M-PHY → `ufs-spec-mphy-v5`；UniPro → `ufs-spec-unipro-v18-p1/p2/p3`。完整映射见本目录 `specs/_index.md` 的「规范分片 Skill 映射」。
- **FA 分片**：

| Skill | 案例 | 说明 |
|---|---|---|
| `ufs-fa-2026-001-003` | FA-2026-001、FA-2026-002、FA-2026-003 | 3 个案例 |
| `ufs-fa-2026-004-005` | FA-2026-004、FA-2026-005 | 2 个案例 |
| `ufs-fa-2026-006-p1`、`ufs-fa-2026-006-p2` | FA-2026-006 | 大案例证据分片 2 片 |
| `ufs-fa-2026-007-010` | FA-2026-007、FA-2026-008、FA-2026-009、FA-2026-010 | 4 个案例 |
| `ufs-fa-2026-011-p1`、`ufs-fa-2026-011-p2` | FA-2026-011 | 大案例证据分片 2 片 |
| `ufs-fa-2026-012` | FA-2026-012 | 1 个案例 |
| `ufs-fa-2026-013-015` | FA-2026-013、FA-2026-014、FA-2026-015 | 3 个案例 |
| `ufs-fa-2026-016-p1`、`ufs-fa-2026-016-p2`、`ufs-fa-2026-016-p3` | FA-2026-016 | 大案例证据分片 3 片 |
| `ufs-fa-2026-017` | FA-2026-017 | 1 个案例 |

- FA 案例→Skill 的完整映射见本目录 `fa_problem/_index.md` 的「所在 Skill」列；大案例（006、011、016）每个分片都含完整案例文本，仅证据图片按分片子集拆分，见各案例的 `_split-parts.md`。

## 问题路由

| 问题类型 | 必读参考 | 下游分片 | 输出重点 |
|---|---|---|---|
| 规范问答（JEDEC/MIPI 条款、字段、索引、示例协议） | `references/standards-qa.md`、`specs/_index.md`、`specs/_keyword-cheatsheet.md` | 按分片映射加载 `ufs-spec-*` Skill 的 `specs/<spec-dir>/` | 条款号/字段/版本差异/规范与产品差异 |
| 产品问答（某产品是否支持、如何使用、版本差异、配置建议） | `references/product-qa.md`、`references/source-registry.md` | **本入口 `products/` 尚未建立**；产品能力结论按资料标注 | 产品/版本/平台差异/能力与限制 |
| 客户问题（现场失效、掉盘、性能异常、兼容性） | `references/fa-qa.md`、`fa_problem/_index.md` | 按「所在 Skill」加载 `ufs-fa-*` Skill 读取 `fa_problem/<case-id>/` | 证据分层/根因/临时措施/现场验证步骤 |
| 混合问题（客户问题 + 规范核对 + 产品确认） | 先按 `references/fa-qa.md` 分层，再按需加载 `standards-qa.md` / `product-qa.md` | 可同时涉及规范与 FA 分片 | 分层结论、规范/产品/案例分别标注 |

## 统一回答流程

1. **先判型**：按上表确定问题类型；不确定时可按“客户现象 → 产品资料 → 规范条款 → 分析推断”列出完整证据链。
2. **规范类**：先读本目录 `specs/_index.md` 的「规范分片 Skill 映射」→ 加载/进入对应 `ufs-spec-*` Skill → 按该分片规则以其 `specs/<spec-dir>/` 绝对路径 Grep/Read。**不得用相对路径 `specs/...` 或凭记忆给精确值**；跨分片/跨规范问题必须逐个检索相关分片。
3. **FA 类**：先读本目录 `fa_problem/_index.md` 的「所在 Skill」列 → 加载对应 `ufs-fa-*` Skill → 按案例 `case.md`、`_report-map.md`、`evidence/evidence-index.md`、`conclusion.md`、`analysis/hypotheses.md` 读取原文与证据图片；大案例跨分片图片需合看。
4. **产品类**：当前 `products/` 尚未建立。若用户提供产品资料路径，先登记来源再引用；不得用未提供的资料补写具体能力或寄存器值。
5. **证据标签**：结论中必须区分【规范要求】【产品定义】【实测现象】【客户反馈】【分析推断】【待确认】：无证据时标【待确认】；规范/产品/案例冲突时分别陈述，不自行裁决。
6. **跨层问题**：分别检索规范、产品或案例文件后，再给出分层结论；明确区分“规范要求/产品现状/实测现象/推断”。
7. **路径定位**：若 `Base directory for this skill:` 未提供或推导的路径不存在，按对应 `references/*.md` 第 1.0.1 节的回退流程用 Glob/Grep 探测，仍找不到就询问用户实际路径；不要猜测，也不要跳过检索凭记忆作答。
8. **写清检索记录**：回答末尾可附本轮检索关键词、命中分片 Skill、命中章节/案例文件，方便复核。

## 证据标签（回答中必须使用）

- 【规范要求】：来自 JEDEC/MIPI 规范原文的明确要求；引用规范短名 + 章节号。
- 【产品定义】：来自指定产品/版本资料的已声明能力、限制或实现方式；引用产品名 + 版本 + 材料位置。
- 【实测现象】：来自日志、trace、寄存器 dump、波形或复现实验；引用案例编号 + 证据编号。
- 【客户反馈】：客户描述、平台信息或现象报告；尚未独立验证。
- 【分析推断】：基于上述材料的推断、概率或假设，需与已验证事实区分。
- 【待确认】：缺少资料、语料未纳入或证据不足，必须写明还缺什么。

## 规范资料路径规则（摘要）

- 本入口不存放规范原文；先读 `specs/_index.md` 映射，再进入 `ufs-spec-*` Skill。
- 分片 Skill 内必须使用 `<Base directory for this skill:>/specs/<spec-dir>/` 绝对路径检索；不得用 `specs/...` 相对路径，不得硬编码固定路径。
- 详细规则、图描述可靠性、版本限制与回退流程见 `references/standards-qa.md`。特别注意：UniPro 语料为 v1.8（对应 UFS 3.1），与默认 UFS 4.1 不匹配；涉及链路层行为必须声明并标【待确认】。

## 交叉问题边界

- 问题混合 UFS + 非 UFS 内容：只对 UFS 部分应用本 Skill 规则，其他部分按对应领域处理并注明边界。
- 不把某客户案例的特定 FW 行为说成所有 UFS 产品行为，也不把规范要求说成某产品已实现。
- 未纳入规范（JESD220-3A HPB、JESD220F/E、UniPro 2.0、M-PHY v4.1 等）的精确字段/时序不得凭记忆给出，标【待确认】并说明缺哪份规范语料。

## 维护约定

- 新增规范语料：放入独立 `ufs-spec-*` Skill（单 Skill 超过 10MB 按章节分片），并同步更新本入口 `specs/_index.md` 的分片映射与各分片 `_chunk-info.md`。
- 新增 FA 案例：放入相应 `ufs-fa-*` Skill（或新建），并同步更新本入口 `fa_problem/_index.md` 的「所在 Skill」列；大案例按证据图片拆分时写 `_split-parts.md`。
- 维护类 Skill（`spec-corpus-build`、`fa-problem-build`）未随本次拆分打包；如需更新语料/案例请另行提供。
- 每个 Skill 目录应保持 <10MB；超过时继续按章节或证据图片拆分，并更新路由。

## 版本记录

- v4.0 2026-12-22：将原 `ufs-support-expert` 按 <10MB 拆分为入口路由 + 8 个规范分片 + 13 个 FA 分片；入口索引与 `references/*.md` 更新为分片路径和回退规则。
