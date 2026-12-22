# FA-2026-014 报告地图

来源文件：`downloads/WB_Performance_Drop_FA_report_Y1028.pdf`（共 9 页）

说明：本报告为 PPT 导出的失效分析报告（FAR），一页一个分析步骤。以下逐页登记；页码为 PDF 页序。

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面（FAR -- WB performance drop） | 无分析内容 | 报告本身 | 标题「FAR -- WB performance drop」；页脚机密标注（已替换为「原报告标注：客户机密（已脱敏）」）；无日期、无作者署名 | case.md、evidence-index.md（E001） |
| 2 | Summary | 背景、器件信息 | SM2754B / Bics5 SDP/DDP / RM730 MT8189 | Device Information：Controller SM2754B；NAND Bics5 SDP/DDP；FW Version Y0423；Customer 模组厂A；Platform RM730 MT8189；Product Market UFS；Production status N/A；OS Android；Fail Rate 100%(2/2)；Fail Description：执行 `dd if=/dev/zero of=/home/user/testfile bs=8M count=100 oflag=direct`，write performance 掉速，读取寄存器发现 fail 颗粒 `bAvailableWBBufSize` 最高只能到 0x01 | case.md、evidence-index.md（E002） |
| 3 | Root Cause | 根因分析 | FW（PSA / background operation / WB） | F/W 因 PSA protection mode 被触发而不进入 background operation；当 WB available size 用尽时，即使 hibernate mode 已开启也无法 flush；host 在新的 power cycle 后、下发第一笔写命令之前发送 enter hibernate，此场景下 SMI FW 策略不会把 PSA state 改为 soldered | analysis/hypotheses.md、conclusion.md、evidence-index.md（E003） |
| 4 | Fail analysis | 测试数据、分析 | PSA State 定义 | 当 PSA 处于 pre-soldering(0x1) 与 loadcomplete mode(0x2) 时，F/W 会把所有数据保留在 SLC block 并跳过 background operation 以防止数据损坏；PSA State 表（Off 0x00 / Pre-soldering 0x1 / Loading Complete 0x2 / Soldered 0x3）与各状态的 Device handle，含 Case1/Case2 分支 | case.md（测试数据表）、evidence-index.md（E004）、evidence/images/page-004-table-psa-state.png |
| 5 | Fail analysis (cont.) | 根因分析 | PSA Temporary Disable / soldered | device 处于 locked data 且 loading complete state(0x2) 时，若 host 下发命令触发 device 操作或校验 preloaded data 失败，PSA 会进入「Temporary Disable」mode，该状态应由 host 清除并重新走 PSA 流程；但失效样品的 PSA state 处于 soldered(0x3)，按 spec 定义该状态下不能更改任何属性 | analysis/hypotheses.md、evidence-index.md（E005） |
| 6 | Fail analysis (cont.) | 根因分析 | FW global variable（POR/HW reset 判断） | FW 用一个 global variable 判断 device 是否 POR 或 HW reset（A）；host 下发写命令（B）；当 host 把 PSA state 改为 loading complete 后，A 与 B 同时为 True 时 FW 会把 PSA state 设为 soldered；若 host 发送 enter H8 与 exit H8，device FW 会进入 LV2 与退出 LV2 以省电，FW 从 LV2 resume 不属于 POR 或 HW reset 情形，FW 会清除该 global variable，于是 A 为 False | analysis/hypotheses.md、evidence-index.md（E006） |
| 7 | Solution | 纠正措施 | FW（PSA / WB / LV2） | 若 device 处于「Temporary Disable」且 host 未发送 state off，device 会在处理第一笔 WRITE 命令时清除 PSA state；当 write booster 功能启用时 device 会强制禁用 PSA（因为此时 device 应处于 post-soldered，两个机制冲突）；修改 FW flow，使 LV2 resume 也被视为一种 HW reset 或 POR，这样 H8 in/out 之后 PSA state 会变为 soldered | conclusion.md、evidence-index.md（E007） |
| 8 | Conclusion | 阶段结论 | host 行为 / WB flush | Host 应避免在 PSA 置为 loading complete 之后、soldering 之前执行其他操作；Write booster flush 机制不应因 PSA 而被跳过 | conclusion.md、evidence-index.md（E008） |
| 9 | Thank You（致谢/版权页） | 无分析内容 | 报告本身 | 结束页，含版权与商标声明；无分析内容 | 无 |