# FA-2026-001 证据索引

来源报告：`downloads/FFU_issue_FA_report_X0813 1.pdf`（6 页）
状态取值：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | PDF p2 | 文字 | 整机（RM730 高通 SM6375） | 设备信息登记 | Controller: SM2754AB；NAND: BiCS5 SDP/DDP；FW Version: X0524 (R54M-160174)；Platform: RM730 高通 SM6375；Product Market: UFS；Production status: N/A；OS: Android | 报告未给出额外解释 | 【客户反馈】 |
| E002 | PDF p2 | 文字 | 4 台样机 | 平台整机压力测试（FFU 相关） | 在 RM730 高通 SM6375 手机平台测试 FFU and Reboot Stress Test、FFU with IO Test 两项测试时出现卡在 Android logo；Fail Rate: 100%(4/4) | 报告将现象归因于 system table mismatch 导致 F/W 进入 ROM code mode（解释见 p3） | 【客户反馈】 |
| E003 | PDF p3 | 文字 | FW 的 SRAM buffer / system table | 流程分析（文字说明） | FFU 时 host 下发 F/W data，device 使用一个 SRAM buffer 接收；F/W 在该 SRAM buffer 上处理 data 与 table 并清空该 buffer；该平台分 4 次下发整包 FFU 数据，并在数据下发之间发送 WriteBooster state change 命令 | 报告解释：F/W 收到 WB state change 时会把 host data 写回 NAND 并更新 system table，但此时间点 F/W 没有把 table data 重新加载到 buffer、也没有同步最新状态 | 【分析推断】 |
| E004 | PDF p3 | 文字 | F/W | 根因主张（文字，红色标注） | 页面以红色文字写明 "This is the root cause of table mismatch"；页面首行称 "F/W goes into ROM code mode because of system table mismatch happened" | 报告主张的根因 = FFU 未完成即被中断时，F/W 未 reload system table 到 SRAM buffer 且未同步最新状态，导致 system table mismatch | 【分析推断】 |
| E005 | PDF p3 | 文字 | F/W | 判定依据（缺失项） | 第 3 页全部为文字说明，未附 ROM code mode 进入的原始 log、PA trace、system table 比对数据或 FW 内部状态 dump | 报告未说明 root cause 判定所依据的原始记录 | 【待确认】 |
| E006 | PDF p4 | 文字 | F/W | 纠正措施描述 | "When receiving data during FFU not complete but interrupt, F/W will reload system table to SRAM buffer and sync the status" | 报告给出的解决方案：在 FFU 未完成即中断时补做 system table 重新加载与状态同步 | 【分析推断】 |
| E007 | PDF p5 | 图像+文字 | FW FFU_Handler 流程 | 流程图（已人工查看 `evidence/images/page-005-flowchart.png`） | 左图 Original flow：FFU_Handler → Clear table/data on the buffer → Receive data to the buffer → 判断 "Received DONE && No error"；yes 分支为 Do FFU → reload table/data to the buffer → response result to host；no 分支直接 response result to host。右图 Solution flow：在 no 分支插入红色框 "reload table/data to the buffer" 后再 response result to host | 报告解释：解决方案即在 FFU 未完成（DONE 未收到或出错）的分支上补做 table/data 重新加载 | 【分析推断】 |
| E008 | PDF p5 | 图像 | F/W | 验证记录（缺失项） | 页面只呈现 original / solution 两版流程，未见修改后的 FW 版本号、复测数据、Pass/Fail 对比或测试日期 | 无 | 【待确认】 |

## 保留图片清单

| 图片文件 | 来源页 | 对象别名 | 检测方法 | 图中文字/框选/箭头 | 可直接观察到的现象 | 原报告解释 | 人工核对 |
|---|---|---|---|---|---|---|---|
| `evidence/images/page-005-flowchart.png` | PDF p5 | FW FFU_Handler | 流程图（flowchart） | 两个流程列：标题 "Original flow" 与 "Solution flow"；节点文字 FFU_Handler、Clear table/data on the buffer、Receive data to the buffer、判断菱形 "Received DONE && No error"（yes/no 分支）、Do FFU、reload table/data to the buffer、response result to host；Solution flow 的 no 分支新增红色底框节点 "reload table/data to the buffer" | 原流程在未收到 DONE 或出错时跳过 reload 直接回复 host；新流程在该分支补做 reload | 报告给出的解决方案流程 | 已人工查看（2026-09-24） |

## 说明

- 本案例报告未包含任何硬件检测页（无 X-ray、SAT、Decap、显微观察、电性分析），因此不存在硬件类排除证据。
- 报告未给出任何明确的「已排除」项。
- 原报告页面水印与客户栏位含客户名，已按登记表脱敏为「原报告标注：客户机密（已脱敏）」，此处不复现原文。