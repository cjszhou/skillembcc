# FA-2026-012 阶段结论

来源：`downloads/UUHMGKH64GSBB with 500e Gen5 MT8189 掉盘问题1209.pdf`（15 页）

## 已确认事实

1. 客户/代工厂反馈：500e Gen5 MT8189 平台在「开 PSA 烧录 → SMT → 产线 Runin 测试 → PA stress（S3/Warmboot/Coldboot 各 500cycle → 播放 video 1h 左右不开机）」流程中出现无法进系统，Fail 概率 1/168（PDF p3，E002）。
2. 器件：UUHMGKH64GSBB / 64G / FW H1（内部版本 Y0423）；该页器件信息表标题写作「eMMC Info」，与后续 UFS/UniPro 层分析矛盾（PDF p3，E003，【待确认】）。
3. 使用代工厂A 原始 FAIL 机器复现：开机卡在 BIOS 界面无法进系统；PA 可见两次初始化，第二次初始化完成后在 read descriptor 分区时异常（PDF p4，E004）。
4. PA 抓包：UFS 层第一次初始化失败卡在 read flag，第二次 read flag OK 但卡在 read descriptor 分区；UniPro 层切速不成功，PA 只能看到 prepare 与 sleep，host 与 device 一直 line reset 直到结束；host 第一次切 HS-G3 PowerMode 后发了 burst frame 但 device 一直没有打出 burst，第二次切 HS-G3 未成功并 line reset（PDF p5，E005）。
5. 示波器：从 host RX 看 HS-G3 没有切速成功（PDF p6，E006）。
6. 单体复现（MTK6893，UFS2.2 64G&128G 各 3pcs + Y0423ES FW）：队列深度 ≥ 2 时无论是否开启 PSA，大量压力 discard 均使芯片进入 rom code；队列深度 = 1 时不开 PSA pass、开 PSA 加速可打到 unmap issue（PDF p7，E007）。
7. 系统复现（MTK8189，UFS2.2 64G 1pcs + Y0423ES FW）：开 PSA 连续擦除约 40min 打到掉盘；不开 PSA 测试 6 轮 5 轮 pass、1 轮 fail（PDF p8，E009）；关闭 PSA 下模拟大文件→小文件填充删除 60 轮，60 轮 pass（PDF p9，E010）。
8. 按客户 PA stress 流程（播放 video、S3 500cycle、reboot 500cycle）在开/不开 PSA 下均 PASS；模拟客户测试流程（删除 test image 后烧录 recovery image、500cycle S3/reboot、播放 video 1H、删除 video）亦 PASS（PDF p10、p11，E011/E012）。
9. fail sample 的 RMA log 中反复出现 `[PFTL FAIL] T4_Event:0x54 T4_SN:F5 CodeAddr:68 0x0000Bd SysBlkErrCnt:0000 SysReadErBlk:0000 SysReadErXPage:0000`（PDF p12，E013）。
10. 报告根因流程：system spare<4 → FW 进入 urgent state → 处于 PSA mode 且持续 unmap（Host latency<200us）时 unmap 打断 table GC 且 idle 不做 BKOPS → spare 用尽进入 rom code（PDF p13，E014）。

## 已排除项及其适用范围

| 排除项 | 依据 | 适用范围（不得外推） |
|---|---|---|
| 客户 PA stress 流程（video / S3 500cycle / reboot 500cycle）本身触发掉盘 | E011、E012 | 仅限本报告在 MTK8189 + UFS2.2 64G 1pcs + Y0423ES FW 的模拟条件与所列场景 |
| 常规大文件→小文件填充删除场景触发掉盘 | E010（60 轮 60 轮 pass） | 仅限关闭 PSA、线程 8、单一样品、该 flow 与 60 轮范围 |
| 其他容量/版本场景 | 不适用（报告未覆盖 128G 系统级复现） | 报告的单体复现包含 128G，但系统复现与客户场景模拟仅 64G |

## 根因候选

- **H01（报告主张）**：大量 discard/unmap 持续下发导致 table block（system block）不足，FW 进入 rom code 模式，表现为掉盘。报告依据：RMA log PFTL fail（E013）、单体/系统复现结果（E007、E009）、根因流程图（E014）。限制：E010、E011、E012 表明并非任意 discard 场景均可触发；报告未提供升级 FW 后的复测记录，无法完成验证闭环。状态：候选。
- **H02（报告主张）**：PSA 模式 + Host latency < 200us 是加速条件 —— unmap 命令打断 table GC、idle 时不做 BKOPS，导致 spare 用尽进 rom code。报告依据：E007（QD=1 时开 PSA 加速可复现）、E009、E014。限制：E007 中 QD≥2 时不开 PSA 亦全部 fail、E009 中不开 PSA 6 轮有 1 轮 fail，说明该条件是加速而非必要。状态：候选。

## 已验证根因

无（原报告未提供满足验证条件的证据：报告仅称「升级 FW 可以解决问题」，未提供升级后的 FW 版本、复测数据与 Pass/Fail 统计）。

## 缺失证据

- 升级 FW 后的复测/验证记录（版本号、测试条件、Pass/Fail 统计）。
- 「table block 不足」的量化数据：system block spare 计数、table GC 触发次数与时间线。
- host 下发超过 7168 笔 unmap 命令的原始统计记录（PDF p6 为结论性描述）。
- 客户现场实际触发场景的 PA 抓包与 RMA log（报告对现场触发场景的判断为「怀疑」）。
- 器件标签矛盾的解释（PDF p3「eMMC Info」表头 vs UFS/UniPro 层分析）。
- 物理/器件级分析（X-ray、SAM、Decap 等）与 fail sample 的器件级失效定位。
- 报告日期（2025/11/11）与文件名日期（1209）不一致的原因。

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果 | 预期反证结果 | 负责人/状态 |
|---|---|---|---|---|
| 升级后 FW | 在 MTK8189 与客户 500e Gen5 MT8189 平台按系统复现 flow（小文件填盘 95% → 全盘擦除 → idle 10min，打开 PSA）复测，并覆盖 QD=1/2/8 | 不再进入 rom code、不再掉盘，RMA log 无 PFTL FAIL → 支持 H01/H02 | 仍可复现 → H01/H02 不完整或存在其他机制 | 待分配 |
| FW 状态机 | 按 PDF p13 流程图分支做状态注入/观测：system spare 计数、PSA mode、Host latency | 观测到 spare<4 后进入 urgent state，且 unmap 打断 table GC | 分支条件与实际行为不符 → 流程图不成立 | 待分配 |
| 客户现场机器 | 抓取实际掉盘场景的 PA 与 RMA log（含 unmap 笔数、PSA 状态、latency、磁盘整理/手动删除行为） | 现场同样存在持续 unmap 与 table block 不足 → 支持 H01 | 现场无大量 unmap → H01 不适用于该现场失效 | 待分配 |
| 器件 | 核对 UUHMGKH64GSBB 的协议类型与 PDF p3 表格标题「eMMC Info」 | 确认为 UFS 器件（表头笔误）→ 分析层级无误 | 若为 eMMC 器件 → 本报告的分析层级与结论需重审 | 待分配 |
| fail sample | 器件级物理分析与器件级复测 | 未发现物理缺陷 → 支持 FW 机制 | 发现物理缺陷 → 支持 H05 | 待分配 |

## 临时措施

报告未提出明确的临时措施。Solution 中提及「此问题在终端用户场景下存在一定的风险，升级 FW 可以解决问题」（PDF p14），但未给出 FW 版本、发布计划与验证记录。

## 永久纠正措施及验证

报告给出的方向（PDF p14）：
1. 此问题在终端用户场景下存在一定的风险，升级 FW 可以解决问题；
2. Discard 时 FW 需要 check system block 中有没有 spare 空间，如果没有 spare 要做 table GC。

验证状态：**报告未提供升级 FW 后的验证记录**（无升级后 FW 版本号、无复测数据、无 Pass/Fail 统计），纠正措施未被验证。因此 `case_status` 保持 `root-cause-candidate`，`root_cause_status` 为 `candidate`，不得升级为 `corrective-action-verified`。