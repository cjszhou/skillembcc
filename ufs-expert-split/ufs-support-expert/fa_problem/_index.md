# UFS FA 问题索引

FA 案例原文分布在各 `ufs-fa-*` 分片 Skill 的 `fa_problem/<case-id>/` 中；本文件是入口总索引与路由表。这里的内容是案例证据，不自动等同于规范要求或产品定义。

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

| Case ID | 产品/主控 | 平台/项目 | 现象摘要 | 状态 | 路径 | 所在 Skill |
|---|---|---|---|---|---|---|
| FA-2026-001 | SM2754AB | RM730（高通 SM6375） | FFU 过程中断导致 system table 不匹配、FW 进入 ROM code mode，卡 Android logo | root-cause-candidate | [FA-2026-001](FA-2026-001/) | `ufs-fa-2026-001-003` |
| FA-2026-002 | SM2754BB1 | Raptor Lake Chromebook | 顺序读性能低于 250 MB/s 目标：LBA 连续但 PBA 不连续时 FW 仍选 sequential mode，只能执行 4K read | root-cause-candidate | [FA-2026-002](FA-2026-002/) | `ufs-fa-2026-001-003` |
| FA-2026-003 | 128GB UFS 模组（主控未标注） | 品牌商A S390 / Raptor Lake Win11 | 大文件拷贝性能波动，定位为 FW 读优先策略；调整 FW 后拷贝表现恢复正常 | root-cause-verified | [FA-2026-003](FA-2026-003/) | `ufs-fa-2026-001-003` |
| FA-2026-004 | SM2754 | — | PLL 带宽默认值 900KHz 的设定依据（**设计说明，非失效分析**） | evidence-extracted | [FA-2026-004](FA-2026-004/) | `ufs-fa-2026-004-005` |
| FA-2026-005 | SM2754BB1 | UFS3.1 / UFS2.2 平台 | H8 漏电流随机增加：MPHY TX 参考电流模块关闭控制信号存在 CDC 亚稳态（结论基于仿真，非硅验证） | root-cause-candidate | [FA-2026-005](FA-2026-005/) | `ufs-fa-2026-004-005` |
| FA-2026-006 | SM2754BB1 | — | OSC 频率偏低：CP 阶段符合规格、封装后明显偏移，怀疑封装过程（未闭环） | root-cause-candidate | [FA-2026-006](FA-2026-006/) | `ufs-fa-2026-006-p1`、`ufs-fa-2026-006-p2` |
| FA-2026-007 | SM2754BB | SM3350 Card Reader | 卡读卡器压力测试出现 TLC Read Disturb 与 Table1 Over Program 两类 UECC | root-cause-candidate | [FA-2026-007](FA-2026-007/) | `ufs-fa-2026-007-010` |
| FA-2026-008 | SM2754BB | SM3350 + MP Tool（工厂流程） | FT3 Get BIN Level Fail：VU Command 只向 Host 传输 4KB 数据 | root-cause-candidate | [FA-2026-008](FA-2026-008/) | `ufs-fa-2026-007-010` |
| FA-2026-009 | SM2754BB | MTK6893 | 随机写压测（极大主机延迟 + 随机地址频繁跨 2GB）导致 table block 数超阈值进 FATAL error protection | root-cause-candidate | [FA-2026-009](FA-2026-009/) | `ufs-fa-2026-007-010` |
| FA-2026-010 | SM2754BB | M5 | Shmoo 电压测试 ROS：IR drop 频繁导致 VDET 反复 release 与 program | root-cause-candidate | [FA-2026-010](FA-2026-010/) | `ufs-fa-2026-007-010` |
| FA-2026-011 | UFS 128G 模组（主控未标注） | — | FT1 Bin8 失效封装分析；报告结论为「未发现封装异常，需与测试部门继续分析」（**未闭环**） | analyzing | [FA-2026-011](FA-2026-011/) | `ufs-fa-2026-011-p1`、`ufs-fa-2026-011-p2` |
| FA-2026-012 | UFS 64GB 模组（主控未标注） | 500e Gen5 MT8189 | 掉盘：大量 discard/unmap 打断 table GC 进 ROM code | root-cause-candidate | [FA-2026-012](FA-2026-012/) | `ufs-fa-2026-012` |
| FA-2026-013 | SM2754BB | 品牌商C 平台 | PVL 测试 Read Stuck：enhanced CTL read 等待 4KB 读完成后未复位 task index，L2P table 被覆盖 | root-cause-candidate | [FA-2026-013](FA-2026-013/) | `ufs-fa-2026-013-015` |
| FA-2026-014 | SM2754B | RM730 MT8189 | WriteBooster 写性能掉速：PSA 状态未切 soldered | root-cause-candidate | [FA-2026-014](FA-2026-014/) | `ufs-fa-2026-013-015` |
| FA-2026-015 | SM2754BB | QD30 | 写命令卡死：FW 无法触发第 30 笔 RTT，RTT SRAM SER event（物理确认未完成） | root-cause-candidate | [FA-2026-015](FA-2026-015/) | `ufs-fa-2026-013-015` |
| FA-2026-016 | RM750 | 100W/300W Gen4（Alder Lake-N） | S3 测试蓝屏/黑屏：UniPro Relink Flow 中 FTL FBL 流程触发 hang；删除 FTL FBL 后 4 台原 Fail 平台各 500 Cycle PASS | root-cause-verified | [FA-2026-016](FA-2026-016/) | `ufs-fa-2026-016-p1`、`ufs-fa-2026-016-p2`、`ufs-fa-2026-016-p3` |
| FA-2026-017 | SM2754BB | — | 主控切割道正崩（Z1 轴累计偏移）导致 FT1 BIN8 SRAM fail；长期改善 Dual cut 仍 Ongoing | root-cause-candidate | [FA-2026-017](FA-2026-017/) | `ufs-fa-2026-017` |

> 上表「所在 Skill」列给出承载该案例原文的分片 Skill；拆分案例有多个分片（p1/p2/...），需按各 skill 的 `_split-parts.md` 合看。

## 索引统计

| 状态 | 案例数 | Case ID |
|---|---:|---|
| `root-cause-verified` | 2 | FA-2026-003、FA-2026-016 |
| `root-cause-candidate` | 13 | FA-2026-001、002、005、006、007、008、009、010、012、013、014、015、017 |
| `analyzing` | 1 | FA-2026-011 |
| `evidence-extracted` | 1 | FA-2026-004 |

合计 17 个案例。其中 FA-2026-004 为设计说明（非失效分析），FA-2026-011 与 FA-2026-006 按原报告保持未闭环。