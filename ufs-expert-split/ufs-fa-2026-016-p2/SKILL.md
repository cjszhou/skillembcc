---
name: "ufs-fa-2026-016-p2"
description: "UFS FA 案例语料：FA-2026-016 证据分片 2/3（含案例文本与 8 张证据图片；现象：S3 测试蓝屏/黑屏：UniPro Relink Flow 中 FTL FBL 流程触发 hang；删除 FTL FBL）。当询问 FA-2026-016 的现象、证据、根因时使用；跨分片图片按 _split-parts.md 合看。"
---

# UFS FA 案例语料（拆分版）：FA-2026-016 — 证据分片 2/3

> 本 Skill 是 `ufs-support-expert` 拆分版的 FA 案例分片。案例 **FA-2026-016** 图片较多（总计 22 张），拆成 3 个证据分片；本 skill 为第 2/3 片。每个分片都保留完整案例文本文件，仅 `evidence/images/` 不同。

## 包含内容

- 案例：`fa_problem/FA-2026-016/`（相对本 Skill 目录；读取时拼 `<Base directory for this skill:>/fa_problem/FA-2026-016/` 绝对路径）
- 本片包含图片：8 张（见 `fa_problem/FA-2026-016/_split-parts.md` 与 `evidence/evidence-index.md`）
- 本片全部案例文件：`case.md`、`_meta.yaml`、`_report-map.md`、`analysis/hypotheses.md`、`conclusion.md`、`evidence/evidence-index.md`、`logs/`、`evidence/images/`（子集）

## 同案例其他分片

| 分片 | Skill | 图片数 |
|---|---|---|
| 1/3 | `ufs-fa-2026-016-p1` | 7 |
| 2/3 | `ufs-fa-2026-016-p2` | 8 |
| 3/3 | `ufs-fa-2026-016-p3` | 7 |

## 检索与证据规则（MUST）

1. 先读 `case.md`、`conclusion.md`，再按 `evidence/evidence-index.md` 与 `_split-parts.md` 定位证据编号与图片所在分片。
2. 引用必须带案例编号与证据编号（如 `FA-2026-016 / E008`），并按【客户反馈】/【实测现象】/【分析推断】/【待确认】标注；根因是否已验证以 `conclusion.md` 为准。
3. 本片缺失的图片到同案例其他分片 Skill 的 `fa_problem/FA-2026-016/evidence/images/` 读取；缺失时不得凭记忆描述图片内容，标【待确认】。
4. 涉及精确协议字段、错误码、时序时，到 `ufs-spec-*` 分片 Skill 的 `specs/` 检索并给出章节号；规则见 `references/fa-qa.md` 与 `references/source-registry.md`。
5. 入口与全局索引：`ufs-support-expert` 与 `ufs-support-expert/fa_problem/_index.md`。
