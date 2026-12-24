# ufs-expert-split — UFS Support Expert 拆分版

将原 `/workspace/ufs-support-expert`（约 122 MB）按体积与语义拆分为 **22 个 Skill**（1 个入口路由 + 8 个规范分片 + 13 个 FA 分片）。每个 Skill 目录均小于 10 MB，内容与检索规则保持可用。

## 目录结构

```text
ufs-expert-split/
├── README.md
├── split-manifest.json
├── ufs-support-expert/          # 入口路由 Skill：规则、总索引、分片映射（无批量原文）
├── ufs-spec-jesd220g-p1/ ...    # 规范语料分片，各含 SKILL.md + references/ + specs/<spec-dir>/
├── ufs-spec-jesd223f/
├── ufs-spec-mphy-v5/
├── ufs-spec-unipro-v18-p1/ ...
└── ufs-fa-*                     # FA 案例分片，各含 SKILL.md + references/ + fa_problem/<case-id>/
```

## 使用方法

1. **整体安装**：把本目录下所有 Skill 子目录（`ufs-support-expert`、`ufs-spec-*`、`ufs-fa-*`）放到同一个 skills 根目录（例如 `~/.claude/skills/` 或项目 `.trae/skills/`）。入口 Skill 默认按同级目录查找分片；若分片不在同级，按路由规则用 Glob 定位或询问用户。
2. **从入口开始**：提问 UFS 规范、产品或 FA 问题时加载 `ufs-support-expert`，它负责判型并路由到具体 `ufs-spec-*` / `ufs-fa-*` 分片：
   - 规范问题：先读 `ufs-support-expert/specs/_index.md` 的「规范分片 Skill 映射」→ 进入对应 `ufs-spec-*` 分片，在其 `specs/<spec-dir>/` 中 Grep/Read。
   - FA 问题：先读 `ufs-support-expert/fa_problem/_index.md` 的「所在 Skill」列 → 进入对应 `ufs-fa-*` 分片，读取 `fa_problem/<case-id>/`。
3. **也可直接点名分片 Skill**：例如用户已明确要查 JESD220G 的 RPMB 相关章节（位于 `ufs-spec-jesd220g-p2/p3`），可直接加载对应分片；每个分片的 `SKILL.md` 自带目录定位、章节清单与规则。
4. **跨分片问题**：同一规范跨多个分片时，宽泛/跨章节问题需查全同规范相关分片；`_chunk-info.md`（规范）和 `_split-parts.md`（大 FA 案例）给出各分片实际内容清单。

## 分片清单

| Skill | 类型 | 内容 / 覆盖 | 体积（文件字节） |
|---|---|---|---|
| `ufs-support-expert` | 入口路由 | 规则、索引、路由表 | 0.06 MB |
| `ufs-spec-jesd220g-p1` | 规范分片 | JESD220G 1-3 – 12.4.7.2（101 章节） | 6.98 MB |
| `ufs-spec-jesd220g-p2` | 规范分片 | JESD220G 12.4.7.3 – 12.5（3 章节） | 7.37 MB |
| `ufs-spec-jesd220g-p3` | 规范分片 | JESD220G 13.1.1-13.1.3 – E.6.3（51 章节） | 2.74 MB |
| `ufs-spec-jesd223f` | 规范分片 | JESD223F 1-3 – Annex A（63 章节） | 3.67 MB |
| `ufs-spec-mphy-v5` | 规范分片 | M-PHY 1 – Annex G（85 章节） | 5.88 MB |
| `ufs-spec-unipro-v18-p1` | 规范分片 | UniPro 1 – 8.14.3（105 章节） | 7.66 MB |
| `ufs-spec-unipro-v18-p2` | 规范分片 | UniPro 8.14.4 – D.1.1（38 章节） | 7.55 MB |
| `ufs-spec-unipro-v18-p3` | 规范分片 | UniPro D.1.2 – Annex F-G（20 章节） | 0.73 MB |
| `ufs-fa-2026-001-003` | FA 分片 | FA-2026-001、FA-2026-002、FA-2026-003 | 8.94 MB |
| `ufs-fa-2026-004-005` | FA 分片 | FA-2026-004、FA-2026-005 | 5.65 MB |
| `ufs-fa-2026-006-p1` | FA 分片 | FA-2026-006 证据分片 1/2 | 6.94 MB |
| `ufs-fa-2026-006-p2` | FA 分片 | FA-2026-006 证据分片 2/2 | 6.97 MB |
| `ufs-fa-2026-007-010` | FA 分片 | FA-2026-007、FA-2026-008、FA-2026-009、FA-2026-010 | 2.23 MB |
| `ufs-fa-2026-011-p1` | FA 分片 | FA-2026-011 证据分片 1/2 | 5.97 MB |
| `ufs-fa-2026-011-p2` | FA 分片 | FA-2026-011 证据分片 2/2 | 6.15 MB |
| `ufs-fa-2026-012` | FA 分片 | FA-2026-012 | 8.84 MB |
| `ufs-fa-2026-013-015` | FA 分片 | FA-2026-013、FA-2026-014、FA-2026-015 | 3.22 MB |
| `ufs-fa-2026-016-p1` | FA 分片 | FA-2026-016 证据分片 1/3 | 6.97 MB |
| `ufs-fa-2026-016-p2` | FA 分片 | FA-2026-016 证据分片 2/3 | 7.09 MB |
| `ufs-fa-2026-016-p3` | FA 分片 | FA-2026-016 证据分片 3/3 | 6.95 MB |
| `ufs-fa-2026-017` | FA 分片 | FA-2026-017 | 6.95 MB |

## 拆分约定

- **规范语料**：按章节边界连续分片，优先保持章节完整、不拆单个章节文件；每片自带 `_chunk-info.md`、按本片裁剪的 `_meta.yaml`、全文 `_document-map.md`（加拆分说明）、本片 `figures.md` 与 `images/`。共有 466 个章节文件、354 张图片全部保留（跨分片引用的图片在相关分片各保留一份）。
- **FA 案例**：小案例按连续编号合并（如 `ufs-fa-2026-001-003`）；超过单 Skill 限制的三个大案例拆分证据分片：`FA-2026-006`（2 片）、`FA-2026-011`（2 片）、`FA-2026-016`（3 片）。每个分片保留完整案例文本文件，仅 `evidence/images/` 图片子集不同；分片映射见对应 `_split-parts.md`。17 个案例、117 张证据图片全部保留。
- **索引与规则**：入口 `ufs-support-expert` 保留原 `references/*.md`（已更新为分片路径规则）和 `specs/_index.md`、`specs/_keyword-cheatsheet.md`、`fa_problem/_index.md` 的分片路由。
- **已知限制**：`products/` 原目录未建立，拆分版同样未建立；UniPro 语料仍为 v1.8（对应 UFS 3.1），与默认 UFS 4.1 的版本不匹配警告已保留在每个 UniPro 分片的 `SKILL.md` 和入口索引中。

## 校验结果

- 所有 22 个 Skill 的 `SKILL.md` frontmatter `name` 与目录名一致，均含非空 `description`。
- 单 Skill 最大文件字节数 8.94 MB，最大磁盘占用 9.02 MB，全部 < 10 MB。
- 规范章节 466/466、规范图片 354/354、FA 案例 17/17、FA 图片 117/117 全部覆盖，无缺失或错配。
