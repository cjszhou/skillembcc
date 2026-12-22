---
name: "ufs-spec-jesd220g-p3"
description: "JESD220G（UFS 4.1）规范语料分片 3/3：覆盖 13.1.1-13.1.3 – E.6.3（51 个章节文件）。当用户要按规范原文核对 UFS 字段/bit/命令/描述符/时序并需要 JESD220G 本分片章节依据时使用；遵循 ufs-support-expert 规范问答规则，缺失章节按同规范其他分片路由。"
---

# JESD220G 规范语料分片（ufs-spec-jesd220g-p3）

> 本 Skill 是 `ufs-support-expert` 拆分版的规范语料分片，只包含 **JESD220G（UFS 4.1）** 的 `13.1.1-13.1.3 – E.6.3` 章节；规则继承 `ufs-support-expert` 的规范问答模式。本 Skill 可独立被调用；跨分片/跨规范问题按下方路由到其他 Skill。


## 本分片覆盖

- 规范短名：`JESD220G`
- 规范版本：UFS 4.1（适配 UFS 4.1）
- 分片：3/3
- 章节数：51；图片数：27；图表描述数：27
- 语料目录：`specs/jesd220g/`（相对本 Skill 目录；Grep/Read 必须用 `<Base directory for this skill:>/specs/jesd220g/` 绝对路径）
- 实际章节/图片清单：`specs/jesd220g/_chunk-info.md`
- 图表描述：`specs/jesd220g/figures.md`；图片原件：`specs/jesd220g/images/`
- 全文目录：`specs/jesd220g/_document-map.md`（全文目录；本分片实际包含章节见 `_chunk-info.md`）
- 本分片索引：`specs/_index.md`；关键词速查：`specs/_keyword-cheatsheet.md`

## 其他分片（同规范）

| Skill | 分片 | 覆盖章节 | 章节数 |
|---|---|---|---|
| `ufs-spec-jesd220g-p1` | 1/3 | 1-3 – 12.4.7.2 | 101 章节 |
| `ufs-spec-jesd220g-p2` | 2/3 | 12.4.7.3 – 12.5 | 3 章节 |

## 检索与回答规则（MUST）

1. **只用本地原文**：先按 `Base directory for this skill:` 拼出本 Skill 的 `specs/jesd220g/` 绝对路径，再用 Grep 英文原词定位、Read 打开章节；禁止用相对路径 `specs/...`，禁止硬编码固定路径。
2. **精确值必须检索**：字段/bit/offset/命令/IDN/属性/时序/错误码等精确值只能采用本轮实际读到的原文。本分片未命中时，先查同规范其他分片（见上表），仍无则标【待确认】，不得凭记忆补写。
3. **出处可回查**：回答必须写规范短名 + 章节号（如 `JESD220G §<章节号>`），且只引用本轮实际命中的章节；`figures.md` 中 `未校对` 的图描述只能作【推断】/【待确认】。
4. **术语与范围**：字段名/寄存器名/命令名/状态名保留英文原名；非 UFS/存储协议问题按 `ufs-support-expert` 范围规则处理。
5. **详细规则**：见本目录 `references/standards-qa.md`（检索、图描述可靠性、输出规范）与 `references/source-registry.md`（证据源与引用格式）。本分片与入口规则冲突时，本分片只对本 skill 实际包含的原文负责，跨分片结论回到入口 `ufs-support-expert` 路由。
6. **跨规范问题**（如 UFS 命令跨 JESD223F/UniPro/M-PHY）：按 `ufs-support-expert/specs/_index.md` 的分片映射逐个加载相关分片，分层检索后再给结论。

## 典型用法

- 用户问「JESD220G 的某字段/命令/时序/条款依据」且章节落在本分片：直接用本 skill 检索并给出章节出处。
- 命中章节不在本分片：按上表切到对应分片 Skill；若其他分片未安装，明确说明缺失并把相关结论标【待确认】。
