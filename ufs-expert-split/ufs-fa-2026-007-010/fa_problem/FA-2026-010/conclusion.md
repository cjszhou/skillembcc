# FA-2026-010 阶段结论

来源报告：`downloads/SM2754_BICS5_UnionMem_M5ShmooVCC_ROS_W0817.pdf`（7 页）
状态：`root-cause-candidate`（原报告未闭环：给出失效机制与策略修改，但无修改后验证记录）

## 已确认事实

1. 测试环境（PDF p2）：Device SM2754BB；FW Version FW R54M-138597；Sample Bics5 4-Plane DDP 128GB；Platform M5；Duplicate Flow Shmoo Voltage Test。
2. 失效现象（PDF p2）：**ROS (run out of spare)**。
3. VDET 原始判定策略（PDF p3）：
   - VCC 为 Good 且 VCC ≤ VFR（下降参考电压）时：VCC ≥ VRF 持续 **1.08us** 则保持 VCC Good；VCC < VRF 持续 1.08us 则 VCC Good→not Good 或保持 not Good。
   - VCC 为 not Good 且 VCC ≥ VRR（上升参考电压）时：VCC ≥ VRR 持续 1.08us 则 not Good→Good 或保持 Good；VCC < VRR 持续 1.08us 则保持 not Good。
   - 原始策略 **VRR = VFR = 2.2V**，VDET Detecting time = **1.08us**（图示为一条 2.2V 参考电平）。
4. 失效场景（PDF p4）：若 IR drop 非常频繁，"VDET release and program" 频繁发生，导致 FW 进入 ROS (run out of spare)；报告称这是模组厂A（原文客户名已脱敏）压力测试用例的失效场景。
5. 修改后策略（PDF p5、p6）：**VRR 改为 2.3V、VFR 保持 2.2V**（迟滞量 0.1V），VDET 检测时间仍为 1.08us；若发生 IR drop，**FW 不会 release VDET**，以覆盖该压力测试场景。
6. 校验记录：VRR/VFR 与 1.08us 的数值在 p3/p5/p6 文字与图示间一致；本报告无 in/out/Bin/yield 类测试统计表。原文 VRF/VFR 混用【待确认】；封面标题客户（模组厂A）与水印客户（模组厂B）不一致【待确认】。

## 已排除项及其适用范围

- 原报告**未给出任何明确排除项**。
- 原报告未执行任何硬件物理检测（无 X-ray、SAT/C-SAM、Decap、显微观察），因此**不能**依据本报告排除 NAND 或主控硬件方向；该方向状态为「未评估」，适用范围仅限「本报告未覆盖」。
- 报告未做 VCC 供电侧与平台侧对照实验，因此不能排除平台供电、负载瞬态或测试夹具等 IR drop 物理来源。
- p3–p6 的时序图为策略示意图且未标注是否实测（E010），**不能**据其排除或确认任何实测电压行为。

## 根因候选

**候选（失效机制）**：在 Shmoo 电压压力测试中 IR drop 频繁发生，使 VCC 反复回升至参考电平并触发 "VDET release and program"，进而导致 FW 进入 ROS (run out of spare)（来源：PDF p2、p3、p4；Evidence E002、E003、E004）。

- 报告对该机制有明确表述，但仅有策略示意时序图，缺 VCC 实测波形、IR drop 频率、VDET release 次数与 ROS 计数（E010）。
- 按登记表第 2 节，缺少「修复或对照实验使问题消失并有验证记录」这一条，故维持 `候选`，`root_cause_status: candidate`。

**候选（配置成因，弱支持）**：原始策略 VRR = VFR = 2.2V 无迟滞，使 VCC 一旦回升至 2.2V 即被判为 Good，是 VDET 易被反复 release 的配置成因（来源：PDF p3、p5；Evidence E003、E005）。

**候选（纠正措施）**：将 VRR 提高到 2.3V（VFR 保持 2.2V），并在 IR drop 时不 release VDET，可覆盖该压力测试场景（来源：PDF p5、p6；Evidence E005、E006）。该措施为报告主张，尚无实施与验证记录。

## 已验证根因

无（原报告未提供满足验证条件的证据）。

## 缺失证据

| 缺失项 | 说明 | 影响 |
|---|---|---|
| 修改后 FW 版本与重跑记录 | 报告在 p5/p6 给出策略修改后直接进入结束页（p7） | 无法判定措施是否使 ROS 消失 |
| VCC 原始波形 | p3–p6 时序图未标注是否实测，无坐标轴刻度与时间标尺 | 无法复核 IR drop 幅度、频率与 VDET 判定时序 |
| IR drop 频率与幅度 | 报告只写 "very often" | 无法量化触发条件 |
| VDET release / program 次数 | 报告未给出统计 | 无法验证 H01 的因果链与 H02 的改善幅度 |
| ROS 计数 | 报告只给出 ROS 现象 | 无法量化失效严重度 |
| Shmoo 扫描范围与步进 | 报告未给出电压扫描范围、步进、驻留时间 | 无法判断测试条件是否覆盖正常 VCC 工作窗 |
| 样品与失效数量 | 只有型号描述，无数量/编号/批次/对照组 | 无法判断影响范围 |
| 报告自身一致性 | 客户标注（模组厂A vs 模组厂B）与 VRF/VFR 符号不一致 | 报告信息一致性存疑【待确认】 |

## 下一步验证计划

| 验证对象 | 方法 | 预期支持结果（支持 H01/H02） | 预期反证结果（证伪 H01/H02） | 负责人/状态 |
|---|---|---|---|---|
| 失效复现时的 VCC 行为 | 在 M5 平台按 Shmoo Voltage Test 复现，用示波器/PA 抓取 VCC 波形，统计 IR drop 频率与幅度、VDET release/program 次数 | 复现 ROS，且 release/program 次数与 ROS 出现强相关 | 复现 ROS 但无 release/program 发生，说明另有机制 | 待分配 |
| ROS 计数与 spare 消耗 | 记录 ROS 计数与 spare block 消耗轨迹，定位触发路径 | ROS 与 spare 消耗速率同 VDET release 次数正相关 | ROS 与 release 次数无相关性，H01 被削弱 | 待分配 |
| 含 VRR=2.3V 且 IR drop 不 release VDET 的 FW | 使用修改后 FW 在相同 Shmoo 条件下重跑，记录 FW 版本与轮次 | 不再出现 ROS，且波形上无 release/program 窗口 | 仍出现 ROS，H02 被削弱 | 待分配 |
| 迟滞量（H03） | 对 VRR = 2.2 / 2.25 / 2.3 / 2.35V 做对照 Shmoo 测试 | 迟滞量增大后 release 次数单调下降，存在使 ROS 消失的阈值 | 迟滞量与 release 次数无关联，H03 被削弱 | 待分配 |
| IR drop 物理来源（H04） | 更换平台、负载与测试夹具，测量供电侧瞬态 | IR drop 随供电/负载条件改变而改变，指向平台侧来源 | IR drop 与平台侧条件无关，指向器件侧 | 待分配 |
| 测试条件适用性（H05） | 记录 Shmoo 扫描范围与步进，与正常 VCC 工作窗对比；在正常电压范围内追加压测 | 失效仅出现在 Shmoo 扫描的边界档位 | 正常电压范围内同样出现 ROS，说明存在现场风险 | 待分配 |

## 临时措施

原报告未提供临时措施。

## 永久纠正措施及验证

| 措施 | 来源 | 验证状态 |
|---|---|---|
| VDET 策略修改：VRR 由 2.2V 提高至 2.3V（VFR 保持 2.2V，检测时间 1.08us 不变）；若发生 IR drop，FW 不 release VDET，以覆盖压力测试场景 | PDF p5、p6 | **未验证**：原报告未提供修改后 FW 版本号、重跑 Shmoo 电压压力测试的通过记录或 ROS 是否再现的数据（E007），结论保持未闭环 |