---
name: "ufs-fa-2026-001-003"
description: "UFS FA 案例语料：FA-2026-001、FA-2026-002、FA-2026-003。包含案例文本、日志索引与证据图片；当用户询问这些案例的现象、证据、根因、临时措施或 FA 结论时使用；遵循 ufs-support-expert 客户/FA 问答模式。"
---

# UFS FA 案例语料（拆分版）：FA-2026-001、FA-2026-002、FA-2026-003

> 本 Skill 是 `ufs-support-expert` 拆分版的 FA 案例分片，包含案例 FA-2026-001、FA-2026-002、FA-2026-003；规则继承入口 Skill 的客户/FA 模式（见 `references/fa-qa.md`）。

## 包含案例

| Case ID | 产品/主控 | 平台/项目 | 现象摘要 | 状态 | 路径 |
|---|---|---|---|---|---|
| FA-2026-001 | SM2754AB | RM730（高通 SM6375） | FFU 过程中断导致 system table 不匹配、FW 进入 ROM code mode，卡 Android logo | root-cause-candidate | [FA-2026-001](FA-2026-001/) |
| FA-2026-002 | SM2754BB1 | Raptor Lake Chromebook | 顺序读性能低于 250 MB/s 目标：LBA 连续但 PBA 不连续时 FW 仍选 sequential mode，只能执行 4K read | root-cause-candidate | [FA-2026-002](FA-2026-002/) |
| FA-2026-003 | 128GB UFS 模组（主控未标注） | 品牌商A S390 / Raptor Lake Win11 | 大文件拷贝性能波动，定位为 FW 读优先策略；调整 FW 后拷贝表现恢复正常 | root-cause-verified | [FA-2026-003](FA-2026-003/) |

- 本分片索引：`fa_problem/_index.md`（只列本 skill 案例）；全局索引：`ufs-support-expert/fa_problem/_index.md`
- 案例路径：`fa_problem/<case-id>/`（相对本 Skill 目录；读取时拼 `<Base directory for this skill:>/fa_problem/<case-id>/` 绝对路径）

## 检索与证据规则（MUST）

1. 先读 `fa_problem/_index.md` 与目标案例的 `case.md`，再按 `_report-map.md` / `evidence/evidence-index.md` 定位证据，读 `conclusion.md` 与 `analysis/hypotheses.md`；图片在 `evidence/images/`。
2. 引用必须带案例编号与证据编号（如 `FA-2026-011 / E008`），并按【客户反馈】/【实测现象】/【分析推断】/【待确认】标注；根因是否已验证以 `conclusion.md` 的结论状态为准。
3. 证据不足时给出最小补充信息清单，不要把“可能/疑似”写成已验证根因；不要凭记忆补写日志、时序或寄存器数值。
4. 涉及精确协议字段、错误码、时序时，按 `ufs-support-expert/specs/_index.md` 到对应 `ufs-spec-*` 分片 Skill 的 `specs/` 检索并给出章节号。
5. 产品资料目录 `products/` 尚未建立；没有产品版本证据时标【待确认】，不要用同类产品经验补齐。
6. 本 skill 只包含上表案例；其他案例按 `ufs-support-expert/fa_problem/_index.md` 路由到对应 `ufs-fa-*` Skill。
