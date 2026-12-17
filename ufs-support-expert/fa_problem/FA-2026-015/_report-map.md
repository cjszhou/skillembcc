# FA-2026-015 报告地图

来源文件：`downloads/[FAR][模组厂A][SM2754BB1][BICS5] QD30 Write stuck isssue_X0827.pdf`（共 14 页；原始文件名含客户简称，已脱敏，完整路径见 `_meta.yaml`）

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | QD30 Write Stuck issue（封面） | 无分析内容 | 报告本身 | 仅标题与厂商 Logo，无客户名与日期 | — |
| 2 | Summary | 背景 | SM2754BB / BiCS5 DDP 128GB | Device：SM2754BB、Kioxa BICS5 DDP 128GB、FW R54M-160174、UFS Version 2.2；Test flow：Init->reportluns->Write(QD=30)->Check response；Fail symptom：Happened stuck during write command | case.md（E001） |
| 3 | Fail Description | 失效分布 / 测试数据 | 失效样品 | Test Item QD30 Write data；Fail Rate：Fail sample 100%、Others 0%；Fail time <3 mins；Fail condition：FW cannot trigger 30th RTT and stuck、Relink fail、QD1~QD29 write data is normal | case.md（E002） |
| 4 | Fail Analysis | 日志（PA trace） | 协议分析仪 trace | 左表 Host/Device/LUN/Task Tag：交替 WRITE (10) DATA (DATA OUT) 与 READY TO TRANSFER，Task Tag 以 0x1C 为主，末段出现 0x1D；右表 Host/Device/Power Mode：数据帧为 PWM-G1 x2，末尾 Sleep/Line-Reset/Prepare/Burst 为 PWM-G1 x1；红字「No RTT(Task tag=0x1D) from Device then end of trace」「Device does not response ACK, Host try to line-reset and link startup again, device has no response.」 | evidence-index.md（E003）、evidence/images/page-004-trace.png |
| 5 | Fail Analysis | 日志（RMA log） | 失效样品 RMA log | RMA log Entry 00：FUNCTION TYPE 11(SER)、ERROR TYPE 00、Source Multi 08000000、Address Multi 00000EC0；Source Multi 0x8000000 → RTT SRAM parity event；Address Multi 0xEC0 = Base Address（RTT SRAM start address）+ Offset | evidence-index.md（E004）、evidence/images/page-005-log.png |
| 6 | Fail Analysis | 日志（SRAM test tinycode） | 失效样品 | BIST test fail @ Line:1702, u16BT = 4 → BIST_UFSRAM_FAIL() 置位；debug 后 BIST_RTT_IS_FAIL() 置位，RTT SRAM BIST fail | evidence-index.md（E005）、evidence/images/page-006-log.png |
| 7 | Root Cause | 阶段结论 / 假设 | RTT SRAM | RMA log 与 SRAM test tinycode 显示 RTT SRAM 异常；SER event 触发时 FW 复位自身进 ROM code 并保存 RMA log；SER event 在 controller 访问 RTT SRAM 之后触发，RTT UPIU 无法正确发送给 host，host 认为 device 写卡死；建议 PFA 检查 RTT SRAM 状态 | conclusion.md（E006） |
| 8 | Appendix（分隔页） | 无分析内容 | — | 仅「Appendix」标题 | — |
| 9 | SED and SECDED | 测试数据（表格） | SRAM 类型 | ATCM / BTCM / NF Bank / SYS Link / ROM = SECDED；Meta RAID / UPIU Mem = SED（UPIU Mem 一行文字为红色） | evidence-index.md（E007）、evidence/images/page-009-table.png |
| 10 | Efuse and CP result | 测试数据 / 失效分布 | 失效样品 | EFuse 0x00 0x6C 0xA4 0x18 0x20 0x08 0x18 0x10；Fab ID 0；Lot ID P41W88；Wafer 3；Die Location X 41；Die Location Y 54；The sample is pass in CP stage；右侧晶圆分布图 | evidence-index.md（E008）、evidence/images/page-010-map.png |
| 11 | SRAM test in CP stage | 测试数据 | CP 阶段测试条件 | Test environment：HT / LT, PLL, Low/high voltage；Test coverage：All SRAM region；Pass criteria：No any SRAM test fail | evidence-index.md（E009） |
| 12 | RTT SRAM in SM2754 | 测试数据（表格）/ 设计数据 | RTT SRAM | u_dp_rtt_ramx_0（128bit / 72bit / 1.125KB）、_1（128 / 72 / 1.125）、_2（128 / 36 / 0.5625）；RTT SRAM Size=2.8125KB，由 3 个 module 组成；Fail address=0xEC0，bit[11:5]=rtt_addr[6:0]=0x76，bit[4:0]=width position=0x0，fail on u_dp_rtt_ramx_0-bit[8:0]；width position 映射 0x0~0x7→_0、0x8~0xF→_1、0x10~0x13→_2 | evidence-index.md（E010）、evidence/images/page-012-table.png |
| 13 | RTT SRAM Usage in SM2754 | 复现步骤 / 设计说明 | RTT SRAM 使用流程 | 6 步：硬件引擎触发 RTT → buffer 地址与长度信息保存在 RTT SRAM → Device UTP 发送 RTT 给 host → Host 发送 DATAOUT → UTP 接收 DATAOUT 并从 RTT SRAM 取回地址与长度信息 → 用 DMA 把数据搬到 bank | evidence-index.md（E011） |
| 14 | Thank You | 无分析内容 | 报告本身 | 版权与商标声明（Silicon Motion Technology Corporation） | — |

说明：

- 本报告为厂商（主控方）出具给客户（模组厂A）的 FAR，页脚页码与 PDF 页序一致。
- 第 4、5、6 页文字层信息量低（173/179/191 字符），已实际查看整页渲染图并核对截图中的字段与数值。
- 第 9、10、11 页为附录数据页，文字层信息量低（130/191/147 字符），已实际查看整页渲染图。
- 第 12、13 页为附录设计数据页（RTT SRAM 构成与使用流程），文字层信息量低（437/316 字符），已实际查看整页渲染图并核对表格数值。