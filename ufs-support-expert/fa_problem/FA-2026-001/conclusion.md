# FA-2026-001 阶段结论

来源报告：`downloads/FFU_issue_FA_report_X0813 1.pdf`（6 页）
状态：`root-cause-candidate`（原报告未闭环）

## 已确认事实

1. 测试环境（PDF p2）：Controller SM2754AB；NAND BiCS5 SDP/DDP；FW Version X0524 (R54M-160174)；Platform RM730 高通 SM6375；Product Market UFS；Production status N/A；OS Android。
2. 失效现象（PDF p2）：在该平台执行 FFU and Reboot Stress Test 与 FFU with IO Test 时卡在 Android logo。
3. 失效比例（PDF p2）：Fail Rate 100% (4/4)。算术校验 4/4 = 100%，一致。
4. 平台侧时序（PDF p3，报告描述）：该平台分 4 次下发整包 FFU 数据，并在数据下发之间发送 WriteBooster state change 命令；FFU 数据由 device 端一个 SRAM buffer 接收并在处理后被清空。
5. 报告主张（PDF p3）：F/W 因 system table mismatch 进入 ROM code mode；页面以红色文字标注 "This is the root cause of table mismatch"。
6. 报告给出的措施（PDF p4、p5）：FFU 未完成即中断时，F/W 重新加载 system table 到 SRAM buffer 并同步状态；对应流程在 "Received DONE && No error = no" 分支新增 "reload table/data to the buffer" 节点。

## 已排除项及其适用范围

- 原报告**未给出任何明确排除项**。
- 原报告未执行任何硬件失效检测（无 X-ray、SAT、Decap、电性分析），因此**不能**依据本报告排除 NAND/主控贴装、封装或电性方向；该方向状态为「未评估」，适用范围仅限「本报告未覆盖」。
- 报告未提供对照平台或对照 FW 版本的实验，因此不能排除平台/主机侧因素（含平台 FFU 工具行为）。

## 根因候选

**候选**：FFU 过程被中断（未收到 DONE 或出错）时，F/W 未把 system table 重新加载到 SRAM buffer、也未同步最新状态，导致 system table mismatch，F/W 进入 ROM code mode，整机卡在 Android logo（来源：PDF p3、p4、p5；Evidence E003、E004、E006、E007）。

- 报告作者直接以 root cause 表述该机制，但未附原始 log、system table 比对数据与修复后复测记录（E005、E008）。
- 按登记表第 2 节，缺少「修复或对照实验使问题消失并有验证记录」这一条，故维持 `候选`，`root_cause_status: candidate`。

**候选（触发条件）**：平台分 4 次下发 FFU 数据并在中间插入 WriteBooster state change 命令，是该失效的触发时序（来源：PDF p3；Evidence E003）。

## 已验证根因

无（原报告未提供满足验证条件的证据）。

## 缺失证据

| 缺失项 | 说明 | 影响 |
|---|---|---|
| ROM code mode 进入的原始记录 | 无 log、无 PA trace、无寄存器/状态 dump | 无法回查 E004 的判定依据 |
| system table 不匹配的直接比对数据 | 无预期值与实际值对照 | 无法确认 mismatch 的具体条目 |
| 修复后 FW 版本与复测记录 | 原报告仅有方案描述与流程图（p4、p5） | 无法判定措施是否有效 |
| 4 台样机的逐台信息 | 无个体编号、失败时刻、失败时 host 命令序列 | 无法确认 100%(4/4) 的失败模式是否一致 |
| 对照实验 | 无其它平台、其它 FW 版本、无 WB state change 插入的对照 | 无法排除平台侧因素 |
| 硬件检测数据 | 无 X-ray / SAT / Decap / 电性 | 硬件方向无法评估 |

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果（支持 H01） | 预期反证结果（证伪 H01） | 负责人/状态 |
|---|---|---|---|---|
| 含修复的 FW（在中断分支补 reload system table 到 SRAM buffer 并 sync 状态） | 在 RM730 高通 SM6375 平台重跑 FFU and Reboot Stress Test 与 FFU with IO Test，记录 FW 版本与复测轮次 | 卡 Android logo 不再复现，且不再进入 ROM code mode | 仍卡 Android logo 或仍观测到 system table mismatch | 待分配 |
| 失效时的 FW 内部状态 | 复现失效并抓取 ROM code mode 进入前后的 log / PA trace / system table 比对 | 显示 table 未 reload、状态未同步 | 显示 table 已 reload，mismatch 另有来源 | 待分配 |
| 平台命令序列 | 在失效复现时抓取 host 侧 FFU 分包与 WriteBooster state change 命令 trace | 与 p3 描述的「4 次分包 + 中间插入 WB 命令」一致（支持 H02） | 命令序列与该描述不符 | 待分配 |
| 对照实验 | 相同样机在无中间 WB state change 插入 / 单次下发 FFU 的条件下测试 | 失效消失，指向时序触发 | 仍失效，H02 被削弱 | 待分配 |

## 临时措施

原报告未提供临时措施。

## 永久纠正措施及验证

| 措施 | 来源 | 验证状态 |
|---|---|---|
| 收到数据时若 FFU 未完成但被中断，F/W 重新加载 system table 到 SRAM buffer 并同步状态（流程在 "Received DONE && No error = no" 分支新增 "reload table/data to the buffer"） | PDF p4（文字）、PDF p5（流程图） | **未验证**：原报告未提供修改后 FW 版本号、复测数据或 Pass 记录（E008），结论保持未闭环 |