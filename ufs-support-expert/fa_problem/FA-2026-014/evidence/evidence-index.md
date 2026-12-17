# FA-2026-014 证据索引

来源文件：`downloads/WB_Performance_Drop_FA_report_Y1028.pdf`（9 页，以下简称 PDF pN）

说明：本案例无独立日志文件。报告内的寄存器（`bAvailableWBBufSize`）与 PSA state 信息仅以页级文字与表格形式出现，来源页见下表各行。状态取值只用：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`。

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | PDF p1 | 文字 | 报告本身 | 无 | 封面标题「FAR -- WB performance drop」；页脚机密标注已替换为「原报告标注：客户机密（已脱敏）」；页面无日期、无作者署名 | 无 | 【待确认】（报告页面无日期，first_reported 记为 unknown） |
| E002 | PDF p2 | 文字 | SM2754B / Bics5 SDP/DDP / RM730 MT8189 | 器件信息 + 寄存器读取（客户侧） | Controller: SM2754B；NAND: Bics5 SDP/DDP；FW Version: Y0423；Customer: 模组厂A；Platform: RM730 MT8189；Product Market: UFS；Production status: N/A；OS: Android；Fail Rate: 100%(2/2)；Fail Description: 执行 `dd if=/dev/zero of=/home/user/testfile bs=8M count=100 oflag=direct`，write performance 掉速；读取寄存器发现 fail 颗粒 `bAvailableWBBufSize` 最高只能到 0x01 | 无（器件信息与失效描述） | 【客户反馈】（失效现象与寄存器观察来自客户/测试侧反馈，报告未附原始寄存器截图） |
| E003 | PDF p3 | 文字 | FW（PSA / background operation / WB flush） | 无（根因描述） | 三条根因描述：1. F/W 因 PSA protection mode 被触发而不进入 background operation；2. 当 WB available size 用尽时，即使 hibernate mode 已开启也无法 flush；3. host 在新的 power cycle 后、下发第一笔写命令之前就发送 enter hibernate，此场景下 SMI FW 策略不会把 PSA state 改为 soldered | 报告主张的根因（Root Cause） | 【分析推断】（报告作者根因分析；报告未附 FW 状态机实测或日志） |
| E004 | PDF p4 | 表格+文字 | PSA State 定义 | 状态表（规格/实现说明） | 结论句：当 PSA 处于 pre-soldering(0x1) 与 loadcomplete mode (0x2) 时，F/W 会把所有数据保留在 SLC block 并跳过 background operation 以防止数据损坏。PSA State 表共 4 行：Off (0x00) → PSA is not config；Pre-soldering(0x1) → PSA enable and data-in，Case1: host data size <= dPSAMaxDataSize（host 可写数据且 device 把数据保留在 SLC）、Case2: host data size > dPSAMaxDataSize（PSA mode 会被清除 unlock）；Loading Complete(0x2) → Case 1: device 会置为 locked 状态把数据保留在 SLC block、Case 2: 向 host 返回错误；Soldered(0x3) → device 已完成 post-soldering 并清除 PSA state | 说明各 PSA 状态下 device 的处理方式，作为失效分析的判定基础 | 【分析推断】（状态定义，非本次失效的实测记录；表格为定义表，算术校验不适用） |
| E005 | PDF p5 | 文字 | 失效样品的 PSA state | 无（状态分析） | device 处于 locked data 且 loading complete state(0x2) 时，若 host 下发命令触发 device 操作、或校验 preloaded data 失败，PSA 会进入「Temporary Disable」mode；该状态应由 host 清除并重新走 PSA 流程；然而失效样品的 PSA state 处于 soldered state(0x3)，按 spec 定义该状态下不能更改任何属性 | 失效样品已无法按 Temporary Disable 的正常路径恢复，PSA 流程无法复位 | 【分析推断】（「失效样品 PSA state 为 soldered(0x3)」为报告陈述，未附寄存器读取证据） |
| E006 | PDF p6 | 文字 | FW global variable（POR/HW reset 判断） | 无（FW 逻辑说明） | FW 用一个 global variable 判断 device 是否 POR 或 HW reset（A）；host 下发写命令（B）；当 host 把 PSA state 改为 loading complete 后，A 与 B 同时为 True 时 FW 会把 PSA state 设为 soldered；若 host 发送 enter H8 与 exit H8，device FW 会进入 LV2 与退出 LV2 以省电；FW 从 LV2 resume 不属于 POR 或 HW reset 情形，FW 会清除该 global variable，于是 A 为 False | 解释为何 H8 in/out 之后 PSA state 未能切换为 soldered（A 被清除） | 【分析推断】（FW 逻辑说明，非实测日志） |
| E007 | PDF p7 | 文字 | FW（PSA / WB / LV2） | 无（纠正措施） | Solution 三条：1. 若 device 处于「Temporary Disable」且 host 未发送 state off，device 会在处理第一笔 WRITE 命令时清除 PSA state；2. 当 write booster 功能启用时 device 会强制禁用 PSA，因为此时 device 应处于 post-soldered，两个机制冲突；3. 修改 FW flow，使 LV2 resume 也被视为一种 HW reset 或 POR，这样 H8 in/out 之后 PSA state 会变为 soldered | 通过修改 FW flow 使 LV2 resume 视为 POR/HW reset，PSA state 可在 H8 in/out 后切为 soldered | 【分析推断】（报告未提供修复后 FW 版本与复测/验证记录） |
| E008 | PDF p8 | 文字 | host 行为 / WB flush | 无（阶段结论） | Conclusion 两条：1. Host 应避免在 PSA 置为 loading complete 之后、soldering 之前执行其他操作；2. Write booster flush 机制不应因 PSA 而被跳过 | 报告给出的结论与责任划分 | 【分析推断】（结论性描述，无量化验证数据） |
| E009 | PDF p9 | 文字 | 报告本身 | 无 | 结束页「Thank You !」与版权/商标声明；无分析内容 | 无 | 【待确认】（无分析内容） |

## 保留图片清单（与 `evidence/images/` 一一对应）

| 文件名 | 来源页 | 对象/样品 | 检测方法 | 图中文字/箭头/框选/尺寸标注 | 可直接观察到的现象 | 原报告解释 | 人工核对 |
|---|---|---|---|---|---|---|---|
| page-004-table-psa-state.png | PDF p4 | PSA State 定义 | 状态表（整页渲染） | 页面标题「Fail analysis」；结论句「When PSA is in pre-soldering(0x1) and loadcomplete mode (0x2), F/W will keep all data are on the SLC block and skip background operation to prevent data corruption」；表头两列「PSA State」「Device handle」；4 行状态：Off (0x00) / Pre-soldering(0x1) / Loading Complete(0x2) / Soldered(0x3)，其中 Pre-soldering 行内含 Case1、Case2 缩进子项，Loading Complete 行内含 Case 1、Case 2 两个子项；无箭头、框选或尺寸标注 | 表格逐行可读，状态码与状态名一一对应；Case1/Case2 的条件文字分属 Pre-soldering 与 Loading Complete 两行 | 当 PSA 处于 pre-soldering(0x1) 与 loadcomplete mode(0x2) 时 F/W 把数据保留在 SLC 并跳过 background operation 以防数据损坏 | 是（已放大逐行核对 4 行状态、状态码与 Case1/Case2 子项归属） |