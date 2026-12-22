# UFS FA 问题索引（本分片视图：ufs-fa-2026-001-003）

本文件只列本 Skill 所含案例；完整索引见 `ufs-support-expert/fa_problem/_index.md`。这里的内容是案例证据，不自动等同于规范要求或产品定义。

## 目录约定

```text
fa_problem/
└── <case-id>/
    ├── _meta.yaml
    ├── _report-map.md
    ├── case.md
    ├── evidence/
    │   ├── evidence-index.md
    │   └── images/
    ├── logs/
    ├── analysis/
    │   └── hypotheses.md
    └── conclusion.md
```

`case.md` 至少包含：案例编号、客户/项目代号、产品与 FW 版本、主机平台、问题现象、发生条件、复现率、首次发生日期、当前状态和敏感信息级别。

`conclusion.md` 必须区分：已观察事实、已排除项、分析推断、已验证根因、修复方案和验证结果。没有复现或证据支持时，不得写成“已验证根因”。

新报告使用 `fa-problem-build` Skill 转换。该 Skill 负责页级报告地图、数据与图像证据、假设状态和来源回查。

## 状态取值

- `case.md` / `_meta.yaml`：`intake` → `evidence-extracted` → `analyzing` → `root-cause-candidate` → `root-cause-verified` → `corrective-action-verified` → `closed`
- `analysis/hypotheses.md`：`未评估` / `弱支持` / `候选` / `已排除` / `已验证`
- 只有同时满足「有直接证据或可重复实验」「能解释主要失效现象」「关键替代假设已排除」「修复或对照实验使问题消失并有验证记录」四条，才能升级为 `root-cause-verified`。报告中「疑似」「可能」「怀疑」一律只落到 `候选` / `弱支持`。

## 引用与脱敏规则

- 本索引为对外可检索层：**不含 Lot 号、PN、wafer 坐标、EFuse、人名与完整料号**，只写产品/主控代号、平台代号与现象摘要。料号、批次与人员等明细仅在案例目录内部保留，且继承原报告敏感级别。
- 引用本目录内容时必须标注来源等级：`【客户反馈】` / `【实测现象】` / `【分析推断】` / `【待确认】`。
- 引用具体事实时须带案例编号与证据编号（如 `FA-2026-011 / E008`），以便回查到原始 PDF 页码。

## 当前案例

| Case ID | 产品/主控 | 平台/项目 | 现象摘要 | 状态 | 路径 |
|---|---|---|---|---|---|
| FA-2026-001 | SM2754AB | RM730（高通 SM6375） | FFU 过程中断导致 system table 不匹配、FW 进入 ROM code mode，卡 Android logo | root-cause-candidate | [FA-2026-001](FA-2026-001/) |
| FA-2026-002 | SM2754BB1 | Raptor Lake Chromebook | 顺序读性能低于 250 MB/s 目标：LBA 连续但 PBA 不连续时 FW 仍选 sequential mode，只能执行 4K read | root-cause-candidate | [FA-2026-002](FA-2026-002/) |
| FA-2026-003 | 128GB UFS 模组（主控未标注） | 品牌商A S390 / Raptor Lake Win11 | 大文件拷贝性能波动，定位为 FW 读优先策略；调整 FW 后拷贝表现恢复正常 | root-cause-verified | [FA-2026-003](FA-2026-003/) |

> 本分片只包含上表案例；其他案例由同级 `ufs-fa-*` 分片 Skill 提供。
