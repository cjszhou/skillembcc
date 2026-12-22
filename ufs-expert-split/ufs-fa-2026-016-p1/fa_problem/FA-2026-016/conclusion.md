# 阶段结论

来源文件：`downloads/[内部]RM750 UFS3.1 BSOD In S3 Test Analysis....pdf`（27 页）。本结论中每个事实均标注来源页，证据编号对应 `evidence/evidence-index.md`。

## 已确认事实

1. 客户为代工厂B（重庆）与品牌商A；2025.1.27 代工厂B 反馈：使用模组厂A RM750 UFS3.1 `RUGMGKH128DBB` 在 100W/300W Gen4 平台进行 PCR 导入测试时遇见 S3 测试蓝屏和黑屏，Fail Rate 2F/12（2 个 Fail 平台，黑屏和蓝屏都有在 2 个平台上出现过，具体概率未作记录）（PDF p3，E001）。
2. 蓝屏 Stop Code 为 `CRITICAL_PROCESS_DIED`；S3 测试 Flow 为 唤醒（3s ?）→ Delay 60s → Check Device States（8s ?）→ Delay 30s → Sleep 60s → 唤醒（PDF p5，E004）。
3. **交叉测试中 Fail 现象跟随 UFS 样品走**：#1/#2 S3 测试 Fail → 解焊植球 → 在 Fail 平台上更换 S3 测试 PASS 的 UFS（解焊+植球+焊接）→ 测试 500 Cycle × 2 轮 PASS → 换回 #1/#2 原 Fail UFS（植球/焊接）→ 复测，再次 Fail（PDF p5，E004）。
4. 同平台友商 UFS 交叉测试（带 Socket 座子的 #2、#3 平台，50+ Cycles）：#2 平台模组厂A 蓝屏、竞品厂商A PASS、竞品厂商B PASS；#3 平台模组厂A PASS、竞品厂商A NA、竞品厂商B NA（PDF p7，E006）。
5. Windows 系统版本显著影响复现率与复现时间：Win10-22H2-2728 在 500Cycle 内 100% 复现蓝屏和黑屏；Fail 平台 Lan Update 到 Win10-22H2-5487 后无蓝屏和黑屏；切换到 Win11 24H2 1150 后无蓝屏和黑屏（PDF p6，E005）。
6. S3 Sleep 期间 UFS VCC/VCCQ 均会完全掉电（示波器实测），时间约 60s；掉电原因是 Power IC 的 Enable 信号取自 SOC 的 SLP-S3，S3 Sleep 时 SLP-S3 被拉低（PDF p8、p9，E008、E009）。掉电沿实测 Δt 2.962 ms / Δv 860.778 mV / Δv/Δt 290.58 V/s，上电沿 Δt 921.803 µs / Δv 840.003 mV / Δv/Δt 911.26 V/s，与报告文字 T_Fall 2.96ms / 0.29V/ms、T_Rise 0.92ms / 0.91V/ms 一致（PDF p9，E010）。
7. 蓝屏后 SMI Remote 检查蓝屏当下 UFS 状态：Sample 总体正常，无 UECC、RTBB、VDT 等异常记录；Sample 中发现不确定的 SPOR 记录（PDF p8，E007）。
8. 蓝屏 DMP 关键字段：`BUGCHECK_CODE: ef`、`CRITICAL_PROCESS: svchost.exe`、`ERROR_CODE: (NTSTATUS) 0x92626040`、`SYMBOL_NAME: ntdll!RtlDispatchException+3e`、`FAILURE_BUCKET_ID: 0xEF_svchost.exe_LocalServiceNoNetworkFirewall`、`OSNAME: Windows 10`（PDF p10，E012）。报告对 DMP 的解读为「更多的指向软件和内存因素」，并列出驱动程序问题、软件冲突、内存问题、系统文件损坏四项可能原因（PDF p11，E013）。
9. 现场观察蓝屏现象Ⅰ：电源恢复 → 保持黑屏 → 背光亮 → 屏幕亮一瞬（约 1s）→ 蓝屏；推测平台在唤醒时出现 Fail（PDF p13，E015）。EC log 显示 Fail 平台在对应位置为 `acF //Power off!`，之后没有 `bmS03`（s0→s3）行为，即平台 EC 最后状态为从 Sleep→Active（PDF p15，E017）。
10. 蓝屏 PA 抓包：UFS Packet 在 2802s 处以 SSU(0x20) 结束，没有下一次 Nopout/Nopin；UniPro 层 UFS Device 在 2802s 进入 H8，Host 在 2861.34s 发送 Line-Reset 重新 Initial，2861.37s 发送 `PACP_EPR_ind`，之后再次发送 Line-Reset，Device 响应 Line-Reset 命令后卡住（PDF p18，E020）。
11. 示波器确认 S3 PASS 时 Device 有响应，PA 中无 Response 属协议分析仪在此处丢包所致；Fail 波形中 Host 有继续给 UFS Device 发命令，Device 也有回复（PDF p17，E019）。
12. TFW 调试中：TFW-Y0226-V8 复现蓝屏且备注「当下 Link lost event 举起，FW 要做 relink，但是 relink 到一半卡在 UniPro Task done」；TFW-Y0228-V1 蓝屏且备注「SMI RD 在此处发现怀疑点」；TFW-Y0228-V2 首轮 855+ Cycle PASS（#2 平台）；TFW-Y0228-V3 首轮 657+ Cycle PASS（#1 平台）（PDF p20，E022）。
13. Uart log 显示 UniPro Link Lost，在 relink 一半时卡在 UniPro Task done（PDF p21，E024）。分析 Pass/Fail PA 发现 S3 唤醒 UniPro 重新 Initial 时，主机在第一次 line-Reset 之后又发送了一次 End Point Reset；分析 Pass/Fail Uart Log 显示 FW 正在等待 `UFSDC_DEVICE_CONTROL_STATUS_UCRDY` 寄存器状态（PDF p22，E025；PDF p23，E026）。
14. **删除 Relink Flow 中 FTL FBL 流程后，原本 Fail 的平台测试 PASS（#1、#2、#3、#4 共 4pcs Fail 平台各 500 Cycle Pass）**（PDF p24，E027）。

## 已排除项及其适用范围

| 排除项 | 排除依据（证据） | 适用范围限定（不得扩大） |
|---|---|---|
| Windows 系统版本作为根因 | 在未变更 Windows 版本（Win10 22H2 19045.2728）的前提下，仅删除 UFS FW 中 Relink Flow 的 FTL FBL 流程后，原 Fail 平台各 500 Cycle PASS（PDF p24，E027） | **保留限定**：PDF p6 明确显示系统版本显著影响复现率与复现时间——Win10-22H2-2728 在 500Cycle 内 100% 复现，升级到 Win10-22H2-5487 或 Win11 24H2 1150 后无蓝屏和黑屏；同页测试日报中 Win11 平台后续仍有黑屏/蓝屏记录。因此系统版本属**高复现条件**，不得写成「与系统版本无关」。 |
| 主机侧内存/软件因素作为根因 | Fail 现象跟随 UFS 样品走（PDF p5，E004）；同平台友商 UFS 未复现（PDF p7，E006）；仅修改 UFS FW 后原 Fail 平台 PASS（PDF p24，E027） | 报告未做主机内存诊断与软件环境对照实验；`ERROR_CODE 0x92626040` 为自定义错误码、无标准描述（PDF p11，E013），无法据此排除主机侧存在次要问题。 |
| 平台 S3 期间 VCCQ 掉电作为本次蓝屏的根因 | 在同一掉电条件下，将 #1/#2 Fail 平台上的 UFS 更换为 S3 测试 PASS 的 UFS 后 500 Cycle × 2 轮 PASS，换回原 Fail UFS 复测再次 Fail（PDF p5，E004）；采用 Modern Standby、Power IC Enable 用 S0、VCC/VCCQ 不掉电的 900W Gen5 + 模组厂A UFS2.2 方案未见异常（PDF p9，E011） | **范围严格限定**：报告**未做**「掉电 / 不掉电」的对照实验（例如在 S3 期间维持 SLP-S3 高电平或在 S3 期间保持供电），也未记录平台侧是否修改电源方案。同时 PDF p9、p12 明确指出「S3 Sleep 期间 VCCQ 掉电是违反 SPEC 的行为，此行为可能导致 UFS 在传输数据时发生异常掉电行为，从而引发未知问题」，并建议平台优化电源方案、不能使用 SLP-S3 作为 Power IC 的使能管脚。因此**不得写成「已排除电源掉电」这类全局结论**；该掉电是独立于本次蓝屏根因的平台电源方案问题，需平台侧单独闭环。 |
| `PACP_EPR_ind` UPIU 出现时机可作为 PASS/Fail 判别依据 | 8 组抓包中 PASS / 黑屏 / 黑屏0213 / BSOD / Win11-PASS 场景均出现该 UPIU，且 △t 量级一致（PDF p27，E029）；报告结论「各种 PASS/Fail 场景下，PACP_EPR_ind UPIU 出现的时机无特殊规律」（PDF p27，E030） | 表1 第 8 列（Win11-PASS）的 △t(EPR-line-reset) = 302.67003 ms 与同列约 2.62 ms 量级不一致，是否属异常点未确认（【待确认】）。 |
| PA 抓包中唤醒后 UPIU 无 Device Response 属 UFS 侧无响应 | 示波器确认 S3 PASS 时 Device 有响应，PA 中无 Response 属协议分析仪丢包所致（PDF p17，E019） | 仅限定于「协议分析仪在此处丢包」这一现象；协议分析仪丢包的具体触发条件报告未说明。 |
| 平台/主机侧额外发送 End Point Reset 作为根因 | S3 PASS 抓包同样出现该序列（PDF p19，E021）；报告结论该 UPIU 出现时机无特殊规律（PDF p27，E030）；未修改 Host/平台侧、仅删除 UFS FW 的 FTL FBL 流程后原 Fail 平台各 500 Cycle PASS（PDF p24，E027） | 未做「平台侧不发送 End Point Reset」的对照实验；该 Host 行为在协议层面的必要性未评估。 |
| SMI Remote 检查未发现 UECC/RTBB/VDT 等异常 | PDF p8（E007） | 仅限定于「蓝屏当下 #2 平台该 Sample 的 SMI Remote 检查项」；不能推广为「UFS 无任何异常记录」，同页同时记录到不确定的 SPOR 记录。 |

## 根因候选

无独立于已验证根因的候选项。报告在 p22 使用的措辞为「Unipro 在 Relink Flow 中执行 FTL FBL 时有概率导致 UFS link Status Check 失败而 Hang 住」「检视 Unipro Initial Flow, 怀疑 Fail 点如下」（PDF p22，E025），该措辞本身属分析推断；其升级为已验证根因的依据见下节「已验证根因」。

## 已验证根因

**根因（PDF p25 原文）：S3 唤醒时，UniPro Link Startup 时会再发一次 End Point Reset，模组厂A UFS FW 在此场景下存在 Bug。**

具体机理（报告表述，PDF p22、p23、p25）：S3 唤醒时 UniPro 重新 Initial，主机在第一次 line-Reset 之后又发送了一次 End Point Reset（`PACP_EPR_ind`）；模组厂A UFS FW 在该场景下于 Relink Flow 中执行 FTL FBL，有概率导致 UFS link Status Check 失败，FW 卡在等待 `UFSDC_DEVICE_CONTROL_STATUS_UCRDY` 寄存器状态而 hang（PDF p22 的 FBL Flow 节点标注「Stuck Here!」，PDF p23 的 Relink flow 分支旁注「Stuck here! FW is waiting for UFSDC_DEVICE_CONTROL_STATUS_UCRDY register status」）。

**验证动作与证据页码（满足 `已验证` 的四项条件）**：

| 条件 | 满足情况 | 证据页码 / 编号 |
|---|---|---|
| 1. 有直接证据或可重复实验支持 | Uart log 直接显示 UniPro Link Lost、relink 一半卡在 UniPro Task done（V1 Fail 侧反复出现同一 `LR 0xa852 0 1 4 2 fd 80`）；PA 与 Uart Log 指向同一等待点 | PDF p21（E024）、PDF p22（E025）、PDF p20 TFW-Y0226-V8 备注（E022） |
| 2. 能解释主要失效现象和样品分布 | 解释「Fail 现象跟随 UFS 走」：同平台换 UFS 后 500 Cycle × 2 轮 PASS、换回复测 Fail；解释同平台友商 UFS 不复现；解释失效发生在 S3 唤醒阶段（EC log 停在 Sleep→Active、现场现象Ⅰ为唤醒失败） | PDF p5（E004）、PDF p7（E006）、PDF p15（E017）、PDF p13（E015） |
| 3. 关键替代假设已通过证据排除 | 系统版本、主机内存/软件、平台电源掉电、`PACP_EPR_ind` 出现时机、PA 丢包、平台侧 End Point Reset 六项替代假设的排除与范围限定见上表与 `analysis/hypotheses.md` | PDF p6、p9、p11、p17、p24、p27（E005、E009、E013、E019、E027、E029、E030） |
| 4. 修复/对照实验使问题消失并有验证记录 | **删除 Relink Flow 中 FTL FBL 流程后，#1、#2、#3、#4 共 4pcs 原 Fail 平台各 500 Cycle Pass**；TFW-Y0228-V2 首轮 855+ Cycle PASS（#2 平台）、TFW-Y0228-V3 首轮 657+ Cycle PASS（#1 平台）；TFW-Y02281-V3 将 #1~#4 均 FFU 到 TFW-Y0228-V3 后使用客户 QT 标准 S3 测试 Tool EzautoRun 自动测试 500 Cycle PASS | PDF p24（E027）、PDF p20（E022） |

因此 `case_status` = `root-cause-verified`、`root_cause_status` = `verified`。

**验证范围限定（如实记录，不扩大）**：
- 验证在 Win10 22H2 19045.2728 环境（高复现条件）下完成，且验证对象为 #1~#4 共 4pcs 原 Fail 平台（PDF p20、p24）。
- 修复版本为调试 TFW 版本（TFW-Y0228-V2/V3 及 FFU 到 TFW-Y0228-V3 的版本），报告未提供修复后放测 FW 的正式版本号与量产导入状态（PDF p20 表末仅写「使用移除 Uart 功能的 TFW 进行放测」，E023）。
- 报告未提供「保留 FTL FBL 但仅保留其他修正项」的反向对照实验，FTL FBL 作为必要条件的单独确认未完成。

## 缺失证据

1. Lot / 批次号、UFS 样品序列号、样品总数与样品级失效比例（报告仅给出平台级 2F/12）。
2. 蓝屏与黑屏各自的失败概率（报告明确「具体概率未作记录」）。
3. 平台侧电源方案是否最终被修改（PDF p9 仅为建议），以及修改后是否复现。
4. 修复后放测 FW 的正式版本号、量产导入状态与量产后的市场反馈。
5. 主机侧内存诊断与软件环境对照结果（DMP 分析仅列可能原因）。
6. PDF p6「测试日报」内嵌表格的完整数据（分辨率不足，多数单元格不可辨，【待确认】）。
7. PDF p27 表1 第 8 列（Win11-PASS）△t(EPR-line-reset) = 302.67003 ms 的原始抓包复核（【待确认】）。
8. PDF p16 正文「UFS Packet UPIU 持续约 42s 左右」与 PDF p18 抓包（2802s 结束 → 2861.34s Line-Reset，间隔约 59.3s）不一致的原因（【待确认】）。
9. PDF p14 波形通道标签（UFS_VCC / UFS_VCCQ / TI994_J2C_SDA / TI994_J2C_SCL）与正文「TX/RX 保持 HSG3B 差分模式高电平」描述不一致的原因（【待确认】）。

## 下一步验证计划

| 序号 | 验证对象 | 方法 | 预期支持结果 | 预期反证结果 | 负责人/状态 |
|---:|---|---|---|---|---|
| 1 | 修复后的正式放测/量产 FW | 以正式版本 FW 在 #1~#4 原 Fail 平台执行客户 QT 标准 S3 测试 Tool EzautoRun，循环 ≥500 Cycle，覆盖 Win10 22H2 2728 与升级后系统 | 全部 PASS → 支持 H01 已验证根因可量产闭环 | 出现蓝屏/黑屏 → H01 的修复不完整，需重新界定根因 | 待分配（报告未提供；报告仅记录 TFW-Y0228-V3 的 500 Cycle PASS） |
| 2 | 平台电源方案（SLP-S3 作为 Power IC Enable） | 将 Power IC Enable 改为 S0 或改用 Modern Standby 方案，使 S3 期间 VCC/VCCQ 不掉电，在 Win10 22H2 2728 环境复测 ≥500 Cycle | 无蓝屏/黑屏 → 支持「掉电非本次根因」并闭环 PDF p9/p12 的 SPEC 违规项 | 仍复现蓝屏 → 掉电与蓝屏存在相关性，需重新评估 H02 | 待分配（报告仅给出建议，未记录实施） |
| 3 | Relink Flow 中 FTL FBL 流程的必要性 | 制作「保留 FTL FBL、仅保留其他修正项」的对照 FW 版本，在 #1/#2 原 Fail 平台测试 ≥500 Cycle | 复现蓝屏 → 确认 FTL FBL 为必要条件 | PASS → 根因需重新界定（可能为 V1→V2 的其他修正项） | 待分配 |
| 4 | Uart 打印功能对 S3 唤醒时序的干扰 | 制作「仅保留 Uart、不删除 FTL FBL」的对照版本，测试 ≥500 Cycle；并量化 Uart 打印耗时 | 复现蓝屏 → 支持 Uart 与 FTL FBL 无耦合 | PASS → H08 需升级评估 | 待分配 |
| 5 | PDF p27 表1 第 8 列异常值 302.67003 ms | 回查该次 Win11-PASS 抓包的原始 PA 记录，确认第二个 Line-Reset 与 PACP_EPR_ind 的真实间隔 | 确认 302.67 ms 为真实间隔 → 该列属数据异常点而非转录错误 | 确认为录入错误 → 修正为约 2.62 ms | 待分配 |
| 6 | PDF p6 测试日报表与 PDF p16 的「约 42s」描述 | 调取原始测试日报 Excel 与原始 PA 抓包，逐行/逐段核对 | 与原报告一致 → 消除【待确认】 | 不一致 → 以原始数据为准更新证据索引 | 待分配 |

## 临时措施

报告未给出明确的临时措施（如临时限制出货、临时变更测试条件等）。报告与证据中可识别的过渡动作如下（**均为报告记录的动作或建议，实施状态按原文**）：

1. 调试期间使用 Enable UFS FW Uart 的 TFW 抓取 Fail 当下 UFS 状态（PDF p20）；在 TFW-Y0226-V8 版本发现 Fail 线索、在 TFW-Y0228-V1 版本发现 Fail 怀疑点（PDF p20，E022）。
2. 报告表末记录「使用移除 Uart 功能的 TFW 进行放测」（PDF p20，E023）。
3. 平台侧建议：S3 测试对 UFS 电源没有掉电的要求，建议优化 UFS 电源方案，不能使用 SLP-S3 信号作为 Power IC 的使能管脚（PDF p9，E009）。该建议的客户侧实施状态 unknown。
4. 复现环境选择：Win10 22H2 19045.2728 为高复现环境（500 Cycle 内 100% 复现），被用于集中调试（PDF p6，E005）。

## 永久纠正措施及验证

| 项目 | 内容 | 来源 |
|---|---|---|
| 纠正措施（Solution，原文） | 模组厂A 修改 FW Bug，删除 UniPro Relink Flow 中 FTL FBL 流程，原本 Fail 的平台测试 PASS | PDF p25（E028） |
| 措施性质 | FW 变更（删除 Relink Flow 中的 FTL FBL 流程） | PDF p22、p24、p25（E025、E027、E028） |
| 验证对象 | #1、#2、#3、#4 共 4pcs 原 Fail 平台 | PDF p24（E027） |
| 验证方法与规模 | 删除 FTL FBL 流程后复测，各 500 Cycle；另使用客户 QT 标准 S3 测试 Tool EzautoRun 自动测试（将 #1~#4 均 FFU 到 TFW-Y0228-V3 后）500 Cycle PASS | PDF p24、p20（E027、E022） |
| 验证结果 | **#1,#2,#3,#4 共 4pcs Fail 平台各 500 Cycle Pass**；TFW-Y0228-V2 首轮 855+ Cycle PASS（#2 平台）；TFW-Y0228-V3 首轮 657+ Cycle PASS（#1 平台）；表末结论「V2 和 V3 首轮测试均 PASS」 | PDF p24、p20（E027、E022、E023） |
| 验证流程图示 | PDF p24 流程图在 Relink Flow 的 FTL FBL 节点标注绿色「Remove Here!」并置灰该节点，与 PDF p22 在 FBL Flow 的 UFS Link Startup 节点标注「Stuck Here!」形成「怀疑点 → 移除点」对应 | PDF p22、p24（E025、E027） |
| 未闭环部分 | 修复后放测 FW 的正式版本号、量产导入时间与量产反馈报告未提供；平台侧电源方案（SLP-S3 掉电）的整改未记录 | PDF p20、p9（E023、E009） |

## 状态一致性声明

- `case.md` 的 `status`、`_meta.yaml` 的 `case_status` 均为 `root-cause-verified`。
- `_meta.yaml` 的 `root_cause_status` 为 `verified`，与本节「已验证根因」一致。
- `analysis/hypotheses.md` 中 H01 为 `已验证`（对应本节已验证根因），H02~H07 为 `已排除`（含范围限定），H08 为 `弱支持`。
- 证据条数 30（E001~E030），假设条数 8（H01~H08），与 `_meta.yaml` 的 `evidence_count` / `hypothesis_count` 一致。