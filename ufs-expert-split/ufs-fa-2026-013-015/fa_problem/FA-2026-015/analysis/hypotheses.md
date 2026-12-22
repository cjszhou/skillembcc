# FA-2026-015 假设与排除项

说明：状态取值限定为 `未评估` / `弱支持` / `候选` / `已排除` / `已验证`。报告中的「疑似」「可能」「怀疑」「分析认为」一律落入 `候选` 或 `弱支持`。只有同时满足「有直接证据或可重复实验」「能解释主要失效现象」「关键替代假设已排除」「修复或对照实验使问题消失并有验证记录」四条，才可写 `已验证`。

| Hypothesis ID | 假设 | 支持证据 | 反证/排除证据 | 未完成验证 | 当前状态 |
|---|---|---|---|---|---|
| H01 | RTT SRAM 存在硬失效（parity 错误 / BIST 失败），导致 RTT 相关数据无法正确存取 | E004（RMA log 有 SER event，Source Multi 0x8000000 指向 RTT SRAM parity event，Address Multi 0xEC0）；E005（SRAM test tinycode：BIST test fail、u16BT=4、`BIST_UFSRAM_FAIL()` 与 `BIST_RTT_IS_FAIL()` 置位）；E010（fail address 0xEC0 解码落在 u_dp_rtt_ramx_0-bit[8:0]） | 无（报告未提供反证） | RTT SRAM 的 PFA 物理确认（报告仅建议，未执行）；失效单元是硬缺陷还是 SER 软错误未区分；BIST fail 是否可复现未说明 | 候选 |
| H02 | 机理链：SER event 在 controller 访问 RTT SRAM 之后触发 → FW 复位自身进入 ROM code → RTT UPIU 无法正确发送给 host → host 判定 device 写卡死 | E003（trace 在 Task Tag 0x1D 后结束、device 不回 ACK、host 尝试 line-reset 且 device 无响应）；E004（RMA log 显示 SER event 与 RMA log 保存动作）；E006（报告给出的机理链）；E011（RTT SRAM 在 RTT 流程中承载 buffer 地址与长度信息） | 无（报告未提供反证） | 未提供 FW 复位时刻与 RTT UPIU 发送时刻的时序证据；未说明 RMA log 保存动作是否即报告所称的「FW 复位自身进 ROM code」；无对照样品（QD≤29 通过样品）的 RMA log 比对 | 候选（报告主张，属机理解释，未闭环） |
| H03 | 失效点位于 u_dp_rtt_ramx_0 的 bit[8:0]（由 Address Multi 0xEC0 的位域解码） | E004（Address Multi 0xEC0）；E010（位域说明与 width position 映射） | 无 | Address Multi 的计量单位/编码方式未明示：按字节偏移解释为 3776 Byte，超出 RTT SRAM 合计 2880 Byte（【待确认】）；无 RTT SRAM 物理定位结果佐证 | 候选 |
| H04 | RTT SRAM 仅具备 SED（单比特检错）能力，无法纠正该错误，因而错误持续存在 | E007（SED/SECDED 表中 UPIU Mem 为 SED，且该行以红色标注，暗示与本次失效相关） | E007 仅列出 SRAM 类型的纠错能力，报告未明确 RTT SRAM 是否属于 UPIU Mem（【待确认】） | RTT SRAM 与 UPIU Mem 的归属关系；SER event 的 Source Multi 与 SRAM 类型的对应定义 | 弱支持 |
| H05 | 失效由 CP 阶段之后的环节引入（CP 阶段全 SRAM 区域测试通过，封装/后段引入异常） | E008（The sample is pass in CP stage）；E009（CP 阶段覆盖 All SRAM region，通过判据为无任何 SRAM test fail） | 无 | 报告未提供 CP 实测记录、未提供封装后阶段的 SRAM 复测数据；CP 通过不能反证后段引入，也不能证明失效机理 | 弱支持 |
| H06 | Host 侧 / 测试程序侧因素（QD30 特定负载与时序）直接造成写卡死 | 无（报告未做该方向分析） | E003（device 侧 trace 在 0x1D 后结束、device 不回 ACK 且不响应 relink，现象出现在 device 侧）；E002（QD1~QD29 正常，仅 QD=30 触发） | 测试程序与 host 平台版本；QD30 与 QD29 的时序/负载差异比对；同一 host 上其他器件的对照测试 | 未评估 |
| H07 | QD1~QD29 的写数据通路存在异常 | 无 | E002（报告明确 QD1~QD29 write data is normal） | 该排除仅限报告所述测试条件（同一测试流程、同一器件），未覆盖其他 QD 区间与其他测试项 | 已排除（限报告所述测试条件与 QD1~QD29 写数据项） |

## 备注

- H01 与 H02 是本案例的核心方向，但均未闭环：H01 缺 RTT SRAM 的 PFA 物理确认，H02 缺 FW 复位与 RTT UPIU 发送的时序证据与对照样品。
- H04 的红色标注（PDF p9 UPIU Mem）是报告中的视觉强调，但报告未给出文字解释，不能据此断言 RTT SRAM 属于 UPIU Mem，因此只写 `弱支持`。
- H05 的「CP 通过」只能说明在 CP 阶段的测试条件与覆盖范围内未检出 SRAM 失效，不能推广为「器件在 CP 阶段无任何缺陷」，也不能直接证明失效由后段引入。
- 本报告未提出任何满足验证条件的根因，`conclusion.md` 保持未闭环（`case_status: root-cause-candidate`、`root_cause_status: candidate`）。