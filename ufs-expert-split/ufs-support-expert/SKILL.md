---
name: "ufs-support-expert"
description: "UFS 综合问答入口（拆分版路由）：处理 JEDEC/MIPI 规范、UFS 产品资料、客户问题和 FA/日志分析；规范原文与 FA 案例拆分在同级 ufs-spec-* / ufs-fa-* skill 中。先由本 skill 判型与路由，再加载对应分片 skill；非 UFS 问题不强制套用 UFS 规则。"
---

# UFS 综合问答专家（拆分版入口）

本 Skill 是 UFS 相关问题的统一入口。原语料约 122MB，为满足单个 Skill <10MB，规范原文与 FA 案例已拆分到同级 Skill 目录，本目录只保留规则、索引与路由表。`specs/`、`products/`、`fa_problem/` 三类资料源逻辑上仍分立，不能混为同一事实层级。

## 拆分后的目录布局

假设本 Skill 安装于 `<skills-root>/ufs-support-expert/`：

```text
<skills-root>/
├── ufs-support-expert/          # 本入口：规则、索引、路由（无批量原文）
│   ├── SKILL.md
│   ├── references/              # 各问答模式规则（standards-qa / product-qa / fa-qa / source-registry）
│   ├── specs/_index.md          # 规范与分片 Skill 总索引
│   ├── specs/_keyword-cheatsheet.md
│   └── fa_problem/_index.md     # FA 案例与所在 Skill 总索引
├── ufs-spec-jesd220g-p1/ ...    # 规范语料分片（各含 SKILL.md、references/、specs/<spec-dir>/）
├── ufs-spec-jesd223f/
├── ufs-spec-mphy-v5/
├── ufs-spec-unipro-v18-p1/ ...
└── ufs-fa-*                     # FA 案例分片（各含 SKILL.md、references/、fa_problem/<case-id>/）
```

> 若分片 Skill 不在同一父目录：用 Glob 在 skills 根目录或当前工作区匹配 `**/ufs-spec-*/specs/*/_chunk-info.md` 或 `**/ufs-fa-*/fa_problem/_index.md` 定位；仍找不到则询问用户，禁止硬编码猜测路径。
> 标准位置不存在时的回退顺序和资料源优先级见 [references/source-registry.md](references/source-registry.md)。

## 分片索引

### 规范分片 Skill 映射

| Skill | 规范 | 语料目录 | 分片 | 覆盖章节 | 章节数 |
|---|---|---|---|---|---|
| `ufs-spec-jesd220g-p1` | JESD220G（UFS 4.1） | `jesd220g/` | 1/3 | 1-3 – 12.4.7.2 | 101 |
| `ufs-spec-jesd220g-p2` | JESD220G（UFS 4.1） | `jesd220g/` | 2/3 | 12.4.7.3 – 12.5 | 3 |
| `ufs-spec-jesd220g-p3` | JESD220G（UFS 4.1） | `jesd220g/` | 3/3 | 13.1.1-13.1.3 – E.6.3 | 51 |
| `ufs-spec-jesd223f` | JESD223F（UFSHCI 4.1） | `jesd223f/` | 1/1 | 1-3 – Annex A | 63 |
| `ufs-spec-mphy-v5` | M-PHY（v5.0） | `mphy-v5.0/` | 1/1 | 1 – Annex G | 85 |
| `ufs-spec-unipro-v18-p1` | UniPro（v1.8） | `unipro-v1.8/` | 1/3 | 1 – 8.14.3 | 105 |
| `ufs-spec-unipro-v18-p2` | UniPro（v1.8） | `unipro-v1.8/` | 2/3 | 8.14.4 – D.1.1 | 38 |
| `ufs-spec-unipro-v18-p3` | UniPro（v1.8） | `unipro-v1.8/` | 3/3 | D.1.2 – Annex F-G | 20 |

### FA 案例分片 Skill 映射

| Skill | 案例 | 说明 |
|---|---|---|
| `ufs-fa-2026-001-003` | FA-2026-001、FA-2026-002、FA-2026-003 | 完整案例（3 个） |
| `ufs-fa-2026-004-005` | FA-2026-004、FA-2026-005 | 完整案例（2 个） |
| `ufs-fa-2026-006-p1` | FA-2026-006 | 证据分片 1/2（图片 11 张；文本完整保留） |
| `ufs-fa-2026-006-p2` | FA-2026-006 | 证据分片 2/2（图片 12 张；文本完整保留） |
| `ufs-fa-2026-007-010` | FA-2026-007、FA-2026-008、FA-2026-009、FA-2026-010 | 完整案例（4 个） |
| `ufs-fa-2026-011-p1` | FA-2026-011 | 证据分片 1/2（图片 5 张；文本完整保留） |
| `ufs-fa-2026-011-p2` | FA-2026-011 | 证据分片 2/2（图片 4 张；文本完整保留） |
| `ufs-fa-2026-012` | FA-2026-012 | 完整案例（1 个） |
| `ufs-fa-2026-013-015` | FA-2026-013、FA-2026-014、FA-2026-015 | 完整案例（3 个） |
| `ufs-fa-2026-016-p1` | FA-2026-016 | 证据分片 1/3（图片 7 张；文本完整保留） |
| `ufs-fa-2026-016-p2` | FA-2026-016 | 证据分片 2/3（图片 8 张；文本完整保留） |
| `ufs-fa-2026-016-p3` | FA-2026-016 | 证据分片 3/3（图片 7 张；文本完整保留） |
| `ufs-fa-2026-017` | FA-2026-017 | 完整案例（1 个） |

## 问题路由

先按用户真正要解决的问题选择模式：

| 模式 | 触发特征 | 必读规则 | 原文位置与分片路由 |
|---|---|---|---|
| 规范问答 | “规范要求”“字段/bit/offset/IDN/错误码”“章节依据” | [references/standards-qa.md](references/standards-qa.md) 与 `specs/_index.md`；需要章节梳理时读各分片 `_document-map.md`/`_chunk-info.md` | 按 `specs/_index.md` 的映射加载对应 `ufs-spec-*` 分片 Skill，在其 `specs/<spec-dir>/` 检索 |
| 产品问答 | 型号、产品版本、FW 行为、datasheet、支持能力、版本差异 | [references/product-qa.md](references/product-qa.md) | 本入口 `products/` 尚未建立；无资料时标【待确认】 |
| 客户/FA 问题 | 客户现象、现场日志、复现率、根因、临时措施、8D/FA | [references/fa-qa.md](references/fa-qa.md) | 按 `fa_problem/_index.md` 的「所在 Skill」列加载对应 `ufs-fa-*` 分片 Skill |
| 跨层综合问题 | 同时涉及规范、产品实现和现场现象 | 读取多个模式规则，分层给出结论 | 规范按分片逐个查、FA 按案例分片查，最后分层汇总 |
| 非 UFS 问题 | 与 UFS、存储器件、主机控制器或相关产品无关 | 不加载 UFS 语料，按普通问答处理；若其他 Skill 更匹配则转交 | — |

不要因为用户提到一个 UFS 术语就强制进入规范模式。例如“客户说设备偶发掉盘”首先是 FA 问题；只有需要判断协议要求时才补充规范检索。

### 分片路由步骤（每次涉及规范/FA 时执行）

1. **判型**：按上表确定问题属于规范、产品、客户/FA、跨层或非 UFS。
2. **规范问题**：读本入口 `specs/_index.md` → 找到覆盖目标章节的 `ufs-spec-*` Skill → 加载该 skill（或按其 `SKILL.md` 与 `references/standards-qa.md`）→ 在其 `specs/<spec-dir>/` 用 Grep/Read 检索。宽泛/跨章节问题要查同规范全部分片；跨规范问题（如“WRITE 命令完整路径”）按涉及层次分别到 JESD223F / JESD220G / UniPro / M-PHY 对应分片检索。
3. **FA/客户问题**：读本入口 `fa_problem/_index.md` → 找到案例所在 `ufs-fa-*` Skill（大案例见 `p1/p2/...`）→ 在该 skill 的 `fa_problem/<case-id>/` 读 `case.md`、`conclusion.md`、`_report-map.md`、`analysis/hypotheses.md`、`evidence/evidence-index.md` 与图片；拆分案例按 `_split-parts.md` 合看其他分片图片。
4. **产品问题**：`products/` 尚未建立；先锁定产品/FW/平台/规范版本，资料缺失时标【待确认】并给出所需最小资料清单。
5. **证据与输出**：精确值必须经对应分片实际检索后在回答中标注出处（规范短名 + 章节号；FA 案例编号 + 证据编号）；无法回查标【待确认】。

## 证据与结论标签

回答中按证据类型标注结论：

- **【规范要求】**：本轮实际从 `specs/` 原文检索到的 JEDEC/MIPI 要求（注明分片 Skill 与章节号）。
- **【产品定义】**：指定产品和版本的正式资料直接支持的行为。
- **【实测现象】**：日志、trace、波形或复现实验直接观察到的事实。
- **【客户反馈】**：用户或客户提供但尚未独立验证的信息。
- **【分析推断】**：由多个证据组合得出的判断，必须写出推理依据。
- **【待确认】**：证据不足、版本不明、资料冲突或语料未覆盖。

原有规范模式中的【已确认／推断／待确认】可以继续使用，但在统一入口中优先使用上面的证据标签；不要把客户描述自动升级为规范或产品事实。

## 统一回答流程

1. 用一句话确认问题属于规范、产品、客户/FA、跨层或非 UFS。
2. 确定产品、FW、UFS/UniPro/M-PHY 版本以及主机平台；信息缺失时只追问会改变结论的关键项。
3. 仅加载当前模式需要的 reference 和分片语料，不要每次无条件加载所有分片。
4. 将观测事实、规范要求、产品实现和分析推断分开写。
5. 先给直接结论，再给证据、风险和下一步排查/验证动作。
6. 对精确数值、条款、寄存器、属性、时序和错误码，必须保留可回查出处；无法回查就标【待确认】。

## 规范资料的路径规则

规范模式先读本入口 `specs/_index.md` 的「规范分片 Skill 映射」；实际语料位于 `<skills-root>/<ufs-spec-* skill>/specs/<spec-dir>/`，其中 `jesd220g/`、`jesd223f/` 等是相对该 `specs/` 根目录的子目录名。标准位置不存在时按 `standards-qa.md` 第 1.0.1 节的候选路径回退，禁止凭记忆补写精确值。

## 交叉问题的输出边界

当产品行为与规范要求不一致时，分别列出“规范要求”和“当前产品行为”，不要用产品资料替代规范，也不要用规范推断产品已经实现。客户问题没有足够证据时，给出最小可行的日志、版本、配置或复现补充清单，而不是直接宣布根因。跨分片检索时，结论必须写明命中的分片 Skill 与章节号，不能只写“规范中某处”。

## 维护约定

- 新增规范语料：使用 `spec-corpus-build`（本仓库未随附）生成章节化语料，放入独立 `ufs-spec-*` Skill 的 `specs/<spec-dir>/`；单 skill 控制在 <10MB，超过则按章节拆成 `-pN` 分片并各自提供 `_chunk-info.md`；同步更新本入口 `specs/_index.md` 的分片映射与必要的 `specs/_keyword-cheatsheet.md`。
- 新增产品资料：写入本入口 `products/<product-id>/<version>/`，同步更新 `products/_index.md` 和 `_meta.yaml`（当前尚未建立）。
- 新增 FA 案例：使用 `fa-problem-build`（本仓库未随附）将报告和证据写入对应 `ufs-fa-*` 分片 Skill 的 `fa_problem/<case-id>/`；同步更新本入口 `fa_problem/_index.md` 的「所在 Skill」列；单案例超过限制时拆成 `pN` 证据分片并附 `_split-parts.md`。
- `testcase-review` 与 `testcase-generation` 只依赖本 Skill 的规范模式，不应读取产品或 FA 资料来替代规范条款；其规范检索应按本入口 `specs/_index.md` 定位到具体 `ufs-spec-*` 分片 Skill。

## 版本记录

- v4.0 2026-12-22：因原目录约 122MB，拆分为入口路由 Skill + 8 个规范分片 Skill + 13 个 FA 分片 Skill（均放在 `ufs-expert-split/`，单 Skill <10MB）；本入口保留规则、索引、路由表；更新各分片路径定位与跨分片检索规则。
- v3.1 2026-10-07：`specs/`、`fa_problem/` 迁入本 Skill 目录，资料目录改为以 Skill 目录为根；`products/` 尚未建立，新增时同样放在本目录下。
- v3.0 2026-09-24：重命名为 `ufs-support-expert`，新增统一问题路由、`specs/`/`products/`/`fa_problem/` 三类资料源和证据标签。
