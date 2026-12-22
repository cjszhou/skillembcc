---
name: "ufs-fa-2026-007-010"
description: "UFS FA 案例语料：FA-2026-007、FA-2026-008、FA-2026-009、FA-2026-010。包含案例文本、日志索引与证据图片；当用户询问这些案例的现象、证据、根因、临时措施或 FA 结论时使用；遵循 ufs-support-expert 客户/FA 问答模式。"
---

# UFS FA 案例语料（拆分版）：FA-2026-007、FA-2026-008、FA-2026-009、FA-2026-010

> 本 Skill 是 `ufs-support-expert` 拆分版的 FA 案例分片，包含案例 FA-2026-007、FA-2026-008、FA-2026-009、FA-2026-010；规则继承入口 Skill 的客户/FA 模式（见 `references/fa-qa.md`）。

## 包含案例

| Case ID | 产品/主控 | 平台/项目 | 现象摘要 | 状态 | 路径 |
|---|---|---|---|---|---|
| FA-2026-007 | SM2754BB | SM3350 Card Reader | 卡读卡器压力测试出现 TLC Read Disturb 与 Table1 Over Program 两类 UECC | root-cause-candidate | [FA-2026-007](FA-2026-007/) |
| FA-2026-008 | SM2754BB | SM3350 + MP Tool（工厂流程） | FT3 Get BIN Level Fail：VU Command 只向 Host 传输 4KB 数据 | root-cause-candidate | [FA-2026-008](FA-2026-008/) |
| FA-2026-009 | SM2754BB | MTK6893 | 随机写压测（极大主机延迟 + 随机地址频繁跨 2GB）导致 table block 数超阈值进 FATAL error protection | root-cause-candidate | [FA-2026-009](FA-2026-009/) |
| FA-2026-010 | SM2754BB | M5 | Shmoo 电压测试 ROS：IR drop 频繁导致 VDET 反复 release 与 program | root-cause-candidate | [FA-2026-010](FA-2026-010/) |

- 本分片索引：`fa_problem/_index.md`（只列本 skill 案例）；全局索引：`ufs-support-expert/fa_problem/_index.md`
- 案例路径：`fa_problem/<case-id>/`（相对本 Skill 目录；读取时拼 `<Base directory for this skill:>/fa_problem/<case-id>/` 绝对路径）

## 检索与证据规则（MUST）

1. 先读 `fa_problem/_index.md` 与目标案例的 `case.md`，再按 `_report-map.md` / `evidence/evidence-index.md` 定位证据，读 `conclusion.md` 与 `analysis/hypotheses.md`；图片在 `evidence/images/`。
2. 引用必须带案例编号与证据编号（如 `FA-2026-011 / E008`），并按【客户反馈】/【实测现象】/【分析推断】/【待确认】标注；根因是否已验证以 `conclusion.md` 的结论状态为准。
3. 证据不足时给出最小补充信息清单，不要把“可能/疑似”写成已验证根因；不要凭记忆补写日志、时序或寄存器数值。
4. 涉及精确协议字段、错误码、时序时，按 `ufs-support-expert/specs/_index.md` 到对应 `ufs-spec-*` 分片 Skill 的 `specs/` 检索并给出章节号。
5. 产品资料目录 `products/` 尚未建立；没有产品版本证据时标【待确认】，不要用同类产品经验补齐。
6. 本 skill 只包含上表案例；其他案例按 `ufs-support-expert/fa_problem/_index.md` 路由到对应 `ufs-fa-*` Skill。
