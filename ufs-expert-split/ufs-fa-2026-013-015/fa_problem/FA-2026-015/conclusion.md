# FA-2026-015 阶段结论

来源：`downloads/[FAR][模组厂A][SM2754BB1][BICS5] QD30 Write stuck isssue_X0827.pdf`（14 页；原始文件名含客户简称，已脱敏，完整路径见 `_meta.yaml`）

## 已确认事实

1. 器件与流程：Device SM2754BB、Kioxa BICS5 DDP 128GB、FW R54M-160174、UFS Version 2.2；测试流程 `Init -> reportluns -> Write(QD=30) -> Check response`；失效现象为写命令过程中 stuck（PDF p2，E001）。
2. 失效描述：Test Item 为 QD30 Write data；Fail Rate 为 Fail sample 100%、Others 0%；Fail time < 3 mins；失效条件为 FW 无法触发第 30 笔 RTT 并卡住、Relink fail；QD1~QD29 写数据正常（PDF p3，E002）。
3. PA trace：trace 中 Host `WRITE (10) DATA (DATA OUT)` 与 Device `READY TO TRANSFER` 交替出现，Task Tag 以 0x1C 为主，末段出现 Task Tag 0x1D 的行，随后 trace 以 `End Of Trace` 结束，无 device 侧 RTT（PDF p4，E003）。
4. Power Mode 序列：数据帧期间为 `PWM-G1 x2`；trace 末尾出现 `Line-Reset`、`Sleep`、`Prepare`、`Burst`、`Start Of Burst/Deskew`，Power Mode 均为 `PWM-G1 x1`（PDF p4，E003）。
5. RMA log `Entry 00` 含 `[FUNCTION TYPE]: 11(SER)`、`[Source Multi ]: 08000000`、`[Address Multi]: 00000EC0`（PDF p5，E004）。
6. 在失效样品上运行 SRAM test tinycode：`BIST test fail @ Line:1702, u16BT = 4`，使 `BIST_UFSRAM_FAIL()` 置位；debug 后 `BIST_RTT_IS_FAIL()` 置位，即 RTT SRAM BIST 失败（PDF p6，E005）。
7. RTT SRAM 构成：u_dp_rtt_ramx_0（128bit/72bit/1.125KB）、u_dp_rtt_ramx_1（128/72/1.125）、u_dp_rtt_ramx_2（128/36/0.5625），合计 2.8125KB，由 3 个 module 组成；Fail address 0xEC0 解码为 rtt_addr[6:0]=0x76、width position=0x0，失效位于 u_dp_rtt_ramx_0-bit[8:0]（PDF p12，E010；算术校验见 case.md）。
8. 样品 EFuse 为 `0x00 0x6C 0xA4 0x18 0x20 0x08 0x18 0x10`；Fab ID 0、Lot ID P41W88、Wafer 3、Die Location X 41、Die Location Y 54；样品在 CP 阶段通过（PDF p10，E008）。
9. CP 阶段 SRAM 测试条件：HT / LT、PLL、低/高压；覆盖全部 SRAM 区域；通过判据为无任何 SRAM test fail（PDF p11，E009）。
10. SRAM 纠错能力表：ATCM / BTCM / NF Bank / SYS Link / ROM 为 SECDED；Meta RAID / UPIU Mem 为 SED（UPIU Mem 行为红色标注）（PDF p9，E007）。

## 已排除项及其适用范围

| 排除项 | 依据 | 适用范围（不得外推） |
|---|---|---|
| QD1~QD29 写数据通路异常 | E002 | 仅限报告所述测试流程与 QD1~QD29 写数据项；未覆盖其他 QD 区间、其他测试项与其他测试条件 |
| CP 阶段 SRAM 测试可检出的失效 | E008、E009 | 仅限 CP 阶段的测试环境（HT/LT、PLL、低/高压）与 SRAM 区域覆盖范围；不能推广为「器件在 CP 阶段无任何缺陷」 |

## 根因候选

- **H01（RTT SRAM 存在硬失效）**：RTT SRAM 的 parity 事件与 BIST 失败指向 RTT SRAM 单元异常。
  - 依据强度：RMA log 字段（Source Multi 0x8000000、Address Multi 0xEC0）+ 失效样品上的 BIST 日志（u16BT=4、`BIST_RTT_IS_FAIL()`）+ 设计侧地址位域解码，三者相互印证（E004、E005、E010）。
  - 覆盖性：可以解释「FW 无法触发第 30 笔 RTT」与「device 不响应 relink」；但不能区分硬缺陷与 SER 软错误。
  - 状态：候选（**RTT SRAM 的 PFA 物理确认未完成**）。
- **H02（机理链：SER → FW 复位 → RTT UPIU 未发出 → host 判写卡死）**：报告主张的失效机理。
  - 依据强度：PA trace 现象（Task Tag 0x1D 后 trace 结束、device 不回 ACK、line-reset 后无响应）+ RMA log 的 SER event 与保存动作 + RTT SRAM 在 RTT 流程中的功能（E003、E004、E006、E011）。
  - 覆盖性：报告自述「该行为可以解释为什么 device 没有触发 RTT」。
  - 状态：候选（属机理解释，报告未提供 FW 复位与 RTT UPIU 发送的时序证据，也无 QD≤29 通过样品的 RMA log 对照）。
- **H03（失效点位于 u_dp_rtt_ramx_0-bit[8:0]）**：由 Address Multi 位域解码得出。
  - 依据强度：位域解码与设计表自洽（E004、E010）。
  - 状态：候选（Address Multi 的计量单位/编码方式未明示，按字节偏移解释超出 RTT SRAM 总容量，【待确认】）。
- **H04（RTT SRAM 仅有 SED 纠错导致错误不可纠正）**：状态 `弱支持`。报告未明确 RTT SRAM 与 UPIU Mem 的归属关系，不得据此升级。

## 已验证根因

无（原报告未提供满足验证条件的证据）。

## 缺失证据

- **RTT SRAM 的 PFA 结果** —— 报告仅建议以 PFA 检查 RTT SRAM 状态（PDF p7），未提供结果；这是 H01 无法升级为已验证根因的直接原因。
- Address Multi `0xEC0` 的计量单位与编码定义（按字节偏移解释超出 RTT SRAM 合计 2880 Byte，【待确认】）。
- 失效样品数量、测试阶段、测试软件与 host 平台版本、测试温度条件、协议分析仪型号。
- FW 复位进 ROM code 的时刻与 RTT UPIU 发送时刻的时序证据；RMA log 保存动作与 FW 复位的对应关系。
- QD≤29 通过样品的 RMA log / SRAM BIST 对照数据。
- RTT SRAM 与 UPIU Mem 的归属关系；SER event 的 Source Multi 定义表。
- 失效单元承载的 buffer 地址/长度信息范围（用于判断影响面）。

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果 | 预期反证结果 | 负责人/状态 |
|---|---|---|---|---|
| 失效样品的 RTT SRAM（重点 u_dp_rtt_ramx_0-bit[8:0]） | PFA（物理失效分析，报告建议的方法） | 检出该地址对应的物理缺陷（如单元/连线异常）→ 支持 H01、H03 | 未见物理缺陷 → 指向 SER 软错误或控制器访问时序，H01 需重估 | 待分配（报告仅提出建议，未指派） |
| 同一失效样品 | 重复运行 SRAM test tinycode 与 QD30 写测试（多轮） | BIST 失败与写卡死可重复出现 → 支持 H01 为确定性失效 | BIST 转为通过、写测试不再卡死 → 指向软错误/间歇性失效 | 待分配 |
| QD≤29 通过样品与失效样品 | RMA log 与 BIST 结果对照比对 | 通过样品无 RTT SRAM parity event / BIST fail → 支持 H01 | 通过样品同样存在 RTT SRAM parity event → 削弱 H01 与写卡死的因果 | 待分配 |
| 失效样品 | FW 复位与 RTT UPIU 发送的时序抓取（PA + FW trace） | 抓到「SER → FW 复位 → RTT UPIU 未发出」的时序链 → 支持 H02 | 时序链不成立（如 RTT UPIU 已发出但 host 未响应）→ 否定 H02 | 待分配 |
| RTT SRAM 与 UPIU Mem | 读取设计资料，确认归属关系与纠错能力定义 | 确认 RTT SRAM 属 UPIU Mem（仅 SED）→ 支持 H04 | RTT SRAM 属 SECDED 区域 → 否定 H04 | 待分配 |
| Address Multi 字段 | 读取寄存器/日志格式定义 | 确认 0xEC0 的编码与计量单位 → 关闭【待确认】项 | 编码方式与报告描述不符 → H03 需重估 | 待分配 |
| Host 侧与测试程序 | 更换 host / 测试程序版本，对比 QD30 行为 | 更换后仍卡死 → 支持 device 侧因素，削弱 H06 | 更换后不再卡死 → 支持 H06（host/测试程序侧） | 待分配 |

## 临时措施

报告未提出临时措施或筛选方案（原文未给出）。

## 永久纠正措施及验证

报告未提出永久纠正措施。原报告结论为「RMA log 与 SRAM test tinycode 显示 RTT SRAM 异常」，并建议以 PFA 确认 RTT SRAM 状态（PDF p7）；PFA 未执行、问题未闭环，`case_status` 保持 `root-cause-candidate`，`root_cause_status` 为 `candidate`，不得升级为 `root-cause-verified`。