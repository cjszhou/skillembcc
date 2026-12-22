# FA-2026-012 假设与排除项

说明：状态取值限定为 `未评估` / `弱支持` / `候选` / `已排除` / `已验证`。报告中的「怀疑」「分析认为」一律落入 `候选` 或 `弱支持`。「已验证」需同时满足直接证据/可重复实验、解释主要失效现象、关键替代假设已排除、修复或对照实验使问题消失且有验证记录四条，本案例不满足第 4 条。

| Hypothesis ID | 假设 | 支持证据 | 反证/排除证据 | 未完成验证 | 当前状态 |
|---|---|---|---|---|---|
| H01 | 大量 discard/unmap 持续下发导致 table block（system block）不足，FW 进入 rom code，表现为掉盘 | E007（QD≥2 时无论 PSA 开关，3pcs 全部进 rom code）、E009（开 PSA 连续擦除约 40min 掉盘；不开 PSA 6 轮 1 轮 fail）、E013（RMA log 反复 PFTL FAIL）、E014（流程图 spare<4 → urgent state → spare 用尽进 rom code）、E005/E006（fail 机器 HS-G3 无法切速，与进入 rom code 的表现一致） | E010（关闭 PSA、模拟大文件→小文件删除 60 轮全 pass）、E011、E012（客户 PA stress 流程与模拟客户流程均 pass）→ 说明并非任意 discard 场景均可触发，需满足持续 unmap、无空闲时间等条件 | 升级后 FW 的复测记录（报告未提供）；system block spare 与 table GC 的量化数据；客户现场是否同样存在持续 unmap | 候选 |
| H02 | PSA 模式 + Host latency < 200us 是进入 rom code 的加速条件（unmap 打断 table GC、idle 不做 BKOPS） | E007（QD=1 时开 PSA 加速可打到、开 PSA 不加速 pass、不开 PSA pass）、E009（开 PSA 40min 掉盘）、E014（PSA mode 分支与 latency<200us 分支） | E007（QD≥2 时不开 PSA 亦全部 fail）、E009（不开 PSA 6 轮中有 1 轮 fail）→ PSA 与 latency 是加速条件而非必要条件 | 200us latency 阈值的实测验证；PSA 状态下 BKOPS/table GC 行为的状态机实测；latency 与 unmap 笔数的对应统计 | 候选 |
| H03 | 客户 PA stress 流程（播放 video、S3 500cycle、reboot 500cycle）本身触发掉盘 | 无 | E011（三类场景在开/不开 PSA 下均 Pass）、E012（模拟客户测试流程均 Pass） | 客户现场 1/168 的实际触发条件与现场日志（报告为「怀疑」，未取得现场证据） | 已排除（限本报告在 MTK8189 + UFS2.2 64G + Y0423ES FW 的模拟条件） |
| H04 | 常规大文件→小文件填充删除（非持续 unmap）场景触发掉盘 | 无 | E010（关闭 PSA、线程 8、模拟大文件→小文件填充删除，60 轮 60 轮 pass） | 其他容量（128G）与 FW 版本的同类场景；更长轮次的压力 | 已排除（限该 flow、关闭 PSA、单一样品与 60 轮范围） |
| H05 | 硬件/物理因素（封装、焊接、信号完整性）或器件本体缺陷导致掉盘 | 无 | 无（本报告未做 X-ray / SAM / Decap 等物理分析） | 物理分析（X-ray、SAM、Decap）、fail sample 器件级复测；报告亦未提供器件级失效定位 | 未评估 |

## 备注

- H01 与 H02 是本案例的候选方向，均以「可重复实验（单体/系统复现）+ 日志（PFTL FAIL）+ 状态流程图」为支持，但缺少修复验证（升级 FW 后的复测记录），因此不能升级为 `已验证`。
- H03、H04 的「已排除」严格限定在报告模拟的平台、样品、FW 与轮次范围内，不能外推为「客户侧任何场景都不会触发」。
- 报告对客户现场实际触发场景的判断为「怀疑」（磁盘整理、人为手动删除资料等），属【分析推断】，未取得客户现场日志，故不构成 H03 之外的独立假设证据。
- 本案例 `case_status` 为 `root-cause-candidate`，`root_cause_status` 为 `candidate`。