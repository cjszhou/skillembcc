# FA-2026-010 报告地图

来源文件：`downloads/SM2754_BICS5_UnionMem_M5ShmooVCC_ROS_W0817.pdf`（共 7 页，PDF 1.7，由 PowerPoint 导出）
原报告标注：客户机密（已脱敏）；正文以「模组厂A / 模组厂B（原文标注不一致）」指代原报告客户

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面（模组厂A SM2754 BiCS5 M5 Shmoo Voltage Test Fail） | 无分析内容 | — | 仅标题与客户机密水印（已脱敏）；水印标注客户与标题所属客户不一致，标【待确认】 | — |
| 2 | Summary | 背景 | 样机 / 样品 | Device: SM2754BB；FW Version: FW R54M-138597；Sample: Bics5 4-Plane DDP 128GB；Platform: M5；Duplicate Flow: Shmoo Voltage Test；Fail Symptom: ROS (run out of spare) | case.md、evidence-index.md（E001、E002） |
| 3 | VDET Definition and original Policy | 电性分析 / 背景 | VDET 与 VCC 电压判定 | VCC Good / not Good 的判定条件（以 VFR 为下降参考电压、VRR 为上升参考电压，各需持续 1.08us）；原始策略 VRR = VFR = 2.2V；配 VCC 时序示意图（蓝=VCC is Good、红=VCC is not Good、灰条=VDET Detecting time 1.08us） | evidence/images/page-003-timing-original-policy.png、evidence-index.md（E003）、case.md |
| 4 | VDET Definition and original Policy (Cont.) | 假设 / 电性分析 | VDET release and program | 失效场景：若 IR drop 非常频繁，"VDET release and program" 频繁发生，导致 FW 进入 ROS (run out of spare)；配时序示意图（虚线 VFR 2.2V；青色条=VDET release and Program） | evidence/images/page-004-timing-release-program.png、evidence-index.md（E004）、analysis/hypotheses.md |
| 5 | VDET policy modification for the stress test case | 纠正措施 | VRR / VFR 参考电压 | 修改后策略：VRR 改为 2.3V，VFR 保持 2.2V，VDET 检测时间仍为 1.08us；判定条件文字与 p3 相同；配双虚线时序示意图（上 VRR 2.3V、下 VFR 2.2V） | evidence/images/page-005-timing-policy-modified.png、evidence-index.md（E005）、conclusion.md |
| 6 | VDET policy modification for the stress test case (Cont.) | 纠正措施 | IR drop 下的 VDET 行为 | 修改后行为：若发生 IR drop，FW 不会 release VDET，以覆盖模组厂A（原文客户名已脱敏）压力测试场景；配时序示意图（VCC 在 VFR 2.2V 与 VRR 2.3V 之间波动，无 "VDET release and Program" 青色条） | evidence/images/page-006-timing-no-release.png、evidence-index.md（E006）、conclusion.md |
| 7 | Thank You | 无分析内容 | — | 版权与商标声明、结束页 | — |

## 来源与日志说明

- 本案例无独立日志文件（`logs/` 仅保留 `.gitkeep` 占位）。
- 原报告 7 页中未出现 PA/RMA log、FW log 或 VCC 示波器原始波形页；日志类证据在本案例中缺失，已记入 `_meta.yaml` 的 `known_issues`。
- 报告在给出策略修改（p5、p6）后直接进入结束页，未附修改后重跑 Shmoo 压测的通过记录。