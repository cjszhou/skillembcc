---
name: "ufs-spec-unipro-v18-p3"
description: "UniPro（v1.8）规范语料分片 3/3：覆盖 D.1.2 – Annex F-G（20 个章节文件）。当用户要按规范原文核对 UFS 字段/bit/命令/描述符/时序并需要 UniPro 本分片章节依据时使用；遵循 ufs-support-expert 规范问答规则，缺失章节按同规范其他分片路由。"
---

# UniPro 规范语料分片（ufs-spec-unipro-v18-p3）

> 本 Skill 是 `ufs-support-expert` 拆分版的规范语料分片，只包含 **UniPro（v1.8）** 的 `D.1.2 – Annex F-G` 章节；规则继承 `ufs-support-expert` 的规范问答模式。本 Skill 可独立被调用；跨分片/跨规范问题按下方路由到其他 Skill。

> ⚠️ **UniPro 版本不匹配（回答中必须声明）**：当前 UniPro 语料为 v1.8（对应 UFS 3.1），而 UFS 4.x 配套的链路层规范是 UniPro 2.0。涉及 LinkStartup、PACP 电源协商、DL 层重传/流控等链路层行为时，**不得**把 v1.8 的行为当作 UFS 4.1 的行为陈述，必须标注【待确认】并说明语料版本限制。

## 本分片覆盖

- 规范短名：`UniPro`
- 规范版本：v1.8（适配 UFS 3.1（与默认 UFS 4.1 不匹配，见下方警告））
- 分片：3/3
- 章节数：20；图片数：8；图表描述数：8
- 语料目录：`specs/unipro-v1.8/`（相对本 Skill 目录；Grep/Read 必须用 `<Base directory for this skill:>/specs/unipro-v1.8/` 绝对路径）
- 实际章节/图片清单：`specs/unipro-v1.8/_chunk-info.md`
- 图表描述：`specs/unipro-v1.8/figures.md`；图片原件：`specs/unipro-v1.8/images/`
- 全文目录：`specs/unipro-v1.8/_document-map.md`（全文目录；本分片实际包含章节见 `_chunk-info.md`）
- 本分片索引：`specs/_index.md`；关键词速查：`specs/_keyword-cheatsheet.md`

## 其他分片（同规范）

| Skill | 分片 | 覆盖章节 | 章节数 |
|---|---|---|---|
| `ufs-spec-unipro-v18-p1` | 1/3 | 1 – 8.14.3 | 105 章节 |
| `ufs-spec-unipro-v18-p2` | 2/3 | 8.14.4 – D.1.1 | 38 章节 |

## 检索与回答规则（MUST）

1. **只用本地原文**：先按 `Base directory for this skill:` 拼出本 Skill 的 `specs/unipro-v1.8/` 绝对路径，再用 Grep 英文原词定位、Read 打开章节；禁止用相对路径 `specs/...`，禁止硬编码固定路径。
2. **精确值必须检索**：字段/bit/offset/命令/IDN/属性/时序/错误码等精确值只能采用本轮实际读到的原文。本分片未命中时，先查同规范其他分片（见上表），仍无则标【待确认】，不得凭记忆补写。
3. **出处可回查**：回答必须写规范短名 + 章节号（如 `UniPro §<章节号>`），且只引用本轮实际命中的章节；`figures.md` 中 `未校对` 的图描述只能作【推断】/【待确认】。
4. **术语与范围**：字段名/寄存器名/命令名/状态名保留英文原名；非 UFS/存储协议问题按 `ufs-support-expert` 范围规则处理。
5. **详细规则**：见本目录 `references/standards-qa.md`（检索、图描述可靠性、输出规范）与 `references/source-registry.md`（证据源与引用格式）。本分片与入口规则冲突时，本分片只对本 skill 实际包含的原文负责，跨分片结论回到入口 `ufs-support-expert` 路由。
6. **跨规范问题**（如 UFS 命令跨 JESD223F/UniPro/M-PHY）：按 `ufs-support-expert/specs/_index.md` 的分片映射逐个加载相关分片，分层检索后再给结论。

## 典型用法

- 用户问「UniPro 的某字段/命令/时序/条款依据」且章节落在本分片：直接用本 skill 检索并给出章节出处。
- 命中章节不在本分片：按上表切到对应分片 Skill；若其他分片未安装，明确说明缺失并把相关结论标【待确认】。
