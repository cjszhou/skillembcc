# FA-2026-014 阶段结论

来源：`downloads/WB_Performance_Drop_FA_report_Y1028.pdf`（9 页）

## 已确认事实

1. 器件与环境（PDF p2，E002）：Controller SM2754B、NAND Bics5 SDP/DDP、FW Version Y0423、Customer 模组厂A、Platform RM730 MT8189、Product Market UFS、Production status N/A、OS Android。
2. 失效率（PDF p2，E002）：Fail Rate 100%(2/2)，算术校验 2/2 = 100% ✓。
3. 失效现象（PDF p2，E002）：执行 `dd if=/dev/zero of=/home/user/testfile bs=8M count=100 oflag=direct` 时 write performance 掉速；读取寄存器发现 fail 颗粒 `bAvailableWBBufSize` 最高只能到 0x01。
4. 根因描述（PDF p3，E003）：F/W 因 PSA protection mode 被触发而不进入 background operation；当 WB available size 用尽时，即使 hibernate mode 已开启也无法 flush；host 在新的 power cycle 后、下发第一笔写命令之前就发送 enter hibernate，此场景下 SMI FW 策略不会把 PSA state 改为 soldered。
5. PSA 状态定义（PDF p4，E004）：Off(0x00) PSA is not config；Pre-soldering(0x1) PSA enable and data-in（Case1: host data size <= dPSAMaxDataSize → host 可写且 device 把数据保留在 SLC；Case2: host data size > dPSAMaxDataSize → PSA mode 被清除 unlock）；Loading Complete(0x2)（Case 1: device 置为 locked 把数据保留在 SLC block；Case 2: 向 host 返回错误）；Soldered(0x3) device 已完成 post-soldering 并清除 PSA state。当 PSA 处于 pre-soldering(0x1) 与 loadcomplete mode(0x2) 时，F/W 会把数据保留在 SLC block 并跳过 background operation 以防止数据损坏。
6. Temporary Disable 与失效样品状态（PDF p5，E005）：device 处于 locked data 且 loading complete(0x2) 时，若 host 下发命令触发 device 操作或校验 preloaded data 失败，PSA 会进入「Temporary Disable」mode，该状态应由 host 清除并重新走 PSA 流程；但失效样品的 PSA state 处于 soldered(0x3)，按 spec 定义该状态下不能更改任何属性。
7. FW 变量逻辑（PDF p6，E006）：FW 用 global variable 判断 device 是否 POR 或 HW reset（A）；host 下发写命令（B）；host 把 PSA state 改为 loading complete 后，A 与 B 同时为 True 时 FW 会把 PSA state 设为 soldered；host 发送 enter H8/exit H8 时 device FW 进入/退出 LV2 以省电，FW 从 LV2 resume 不属于 POR 或 HW reset 情形，FW 会清除该 global variable，于是 A 为 False。
8. 解决方案与结论（PDF p7、p8，E007/E008）：Solution 为——若 device 处于「Temporary Disable」且 host 未发送 state off，device 会在处理第一笔 WRITE 命令时清除 PSA state；write booster 功能启用时 device 会强制禁用 PSA（因两机制冲突）；修改 FW flow 使 LV2 resume 也被视为一种 HW reset 或 POR，使 H8 in/out 之后 PSA state 变为 soldered。Conclusion 为——host 应避免在 PSA 置为 loading complete 之后、soldering 之前执行其他操作；Write booster flush 机制不应因 PSA 而被跳过。

## 已排除项及其适用范围

| 排除项 | 依据 | 适用范围（不得外推） |
|---|---|---|
| 失效可由 host 按正常流程「清除 Temporary Disable 并重新走 PSA 流程」解决 | E005：失效样品的 PSA state 处于 soldered(0x3)，按 spec 定义该状态下不能更改任何属性 | 仅限「失效样品 PSA state 已为 soldered(0x3)」这一前提；不能外推为任何情况下 host 都无法清除 Temporary Disable |
| 硬件/物理因素 | 报告未做任何物理分析，既未排除也未支持 | 不适用（报告未涉及，属未评估，不是已排除） |

## 根因候选

- **H01（报告主张）**：FW 因 PSA protection mode 被触发而不进入 background operation，WB available size 用尽后即使 hibernate mode 开启也无法 flush，导致写性能掉速。报告依据：PDF p3 根因第 1、2 条（E003）、PDF p2 的 `bAvailableWBBufSize` 观察（E002）、PDF p4 状态表与结论句（E004）、PDF p7 机制冲突说明（E007）。限制：无原始寄存器 dump、无性能量化数据、无修复后复测记录。状态：候选。
- **H02（报告主张）**：FW 用于判断 POR/HW reset 的 global variable 在 LV2 resume 时被清除（A 为 False），导致 H8 in/out 后 PSA state 无法切为 soldered。报告依据：PDF p6（E006）、PDF p3 根因第 3 条（E003）。限制：无 FW 变量实测或日志，无修改后复测记录。状态：候选。
- **H03**：失效样品 PSA state 停留在 soldered(0x3)，该状态下不能更改任何属性，使 PSA 流程无法复位、PSA 与 WB 冲突无法解除。报告依据：PDF p5（E005）、PDF p4 Soldered 定义（E004）。限制：「失效样品 PSA state 为 soldered(0x3)」为报告文字陈述，未附寄存器读取证据，且未引用具体 spec 条款。状态：候选。
- **H04**：PSA 与 WriteBooster 两机制冲突（PSA 未 soldered 时 WB flush 被跳过）是掉速的直接机制。报告依据：PDF p3、p7、p8（E003/E007/E008）。限制：无 WB flush 被跳过的 FW 路径实测证据与启用/禁用 WB 的对照实验。状态：候选。
- **H05（触发条件）**：host 侧行为（新 power cycle 后、首笔写命令之前发送 enter hibernate；或在 loading complete 之后、soldering 之前执行其他操作）是触发本失效的必要条件。报告依据：PDF p3 根因第 3 条（E003）、PDF p6（E006）、PDF p8 结论（E008）。限制：无 enter/exit H8 时序记录与 host 侧 PSA 流程文档，无对照测试。状态：候选。

## 已验证根因

无（原报告未提供满足验证条件的证据：PDF p7 仅给出 Solution，未提供修复后 FW 版本、复测条件与 Pass/Fail 统计，也未提供性能恢复的量化数据）。

## 缺失证据

- 修复后 FW 的版本号与复测/验证记录（含 `dd` 复现命令与 `bAvailableWBBufSize` 的复测结果）。
- `bAvailableWBBufSize` 的原始寄存器 dump/截图与其时间曲线；失效样品 PSA state 的读取记录与读取方法。
- 性能量化数据：掉速前后的 MB/s 或耗时，以及掉速与 WB buffer 可用量的对应关系。
- enter/exit H8 的时序记录、power cycle 次数与 host 侧 PSA 配置流程文档。
- 「soldered(0x3) 状态下不能更改任何属性」所依据的 spec 条款出处（报告仅称 according by spec. definition）。
- 启用/禁用 WriteBooster 与 PSA 的对照实验（验证 H01/H04）。
- 器件级物理分析（X-ray、SAM、Decap 等）与 fail sample 器件级复测。
- 报告日期（报告页面未出现任何日期）；UFS 协议版本、样品料号与数量明细、WB/PSA 相关配置参数。

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果 | 预期反证结果 | 负责人/状态 |
|---|---|---|---|---|
| 修复后 FW（LV2 resume 视为 POR/HW reset） | 在 RM730 MT8189 + Android 平台按复现条件执行 `dd if=/dev/zero of=/home/user/testfile bs=8M count=100 oflag=direct`，并在 power cycle 后首笔写命令前发送 enter hibernate，读取 `bAvailableWBBufSize` | PSA state 在 H8 in/out 后变为 soldered，`bAvailableWBBufSize` 不再卡在 0x01，写性能恢复正常 → 支持 H01/H02/H04 | 仍掉速、`bAvailableWBBufSize` 仍最高 0x01 → H01/H02 不完整或存在其他机制 | 待分配 |
| 失效样品 PSA 状态 | 读取并记录失效样品的 PSA state 寄存器值（验证是否为 soldered(0x3)） | 确认 soldered(0x3) → 支持 H03 | 若为 loading complete(0x2)/Temporary Disable → H03 需修正 | 待分配 |
| FW 变量逻辑 | 在 enter/exit H8 与 LV2 resume 前后观测 POR/HW reset global variable（A）与写命令标志（B） | A 在 LV2 resume 后被清除为 False → 支持 H02 | A 未被清除 → H02 不成立 | 待分配 |
| host 侧流程 | 记录 host 的 PSA 配置流程与 enter/exit H8 时序；增加「不发送 enter hibernate」的对照测试 | 不发送 enter hibernate 时不复现 → 支持 H05 | 不发送 enter hibernate 仍复现 → H05 非必要条件 | 待分配 |
| WB / PSA 机制 | 做启用/禁用 WriteBooster 的对照测试，观测 WB flush 是否被跳过 | 禁用 WB 时无掉速、启用 WB 时 flush 被跳过 → 支持 H04 | 两种配置下表现一致 → H04 不成立 | 待分配 |
| fail sample 器件 | 器件级物理分析与器件级复测 | 未发现物理缺陷 → 支持 FW 机制 | 发现物理缺陷 → 支持 H07 | 待分配 |

## 临时措施

报告未提出明确的临时措施。可据 PDF p8 结论视为规避方向：host 应避免在 PSA 置为 loading complete 之后、soldering 之前执行其他操作（E008），但报告未给出具体的 host 侧实施方式与验证记录。

## 永久纠正措施及验证

报告给出的纠正措施（PDF p7，E007）：
1. 若 device 处于「Temporary Disable」且 host 未发送 state off，device 会在处理第一笔 WRITE 命令时清除 PSA state；
2. 当 write booster 功能启用时，device 会强制禁用 PSA（因为此时 device 应处于 post-soldered，两个机制冲突）；
3. 修改 FW flow，使 LV2 resume 也被视为一种 HW reset 或 POR，这样 H8 in/out 之后 PSA state 会变为 soldered。

验证状态：**报告未提供修复后的验证记录**（无修复后 FW 版本号、无复测条件与数据、无 Pass/Fail 统计、无性能恢复量化数据），纠正措施未被验证。因此 `case_status` 保持 `root-cause-candidate`，`root_cause_status` 为 `candidate`，不得升级为 `corrective-action-verified` 或 `closed`。