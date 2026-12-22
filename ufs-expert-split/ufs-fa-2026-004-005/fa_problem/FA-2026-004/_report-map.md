# FA-2026-004 报告地图

来源文件：`downloads/SM2754 PLLBW.pdf`（共 7 页，日期 2024.03.21）

> **文档性质声明：本文为设计说明（design note），不是失效分析报告。** 全文说明 `SM2754` PLL 带宽默认值选定为 900KHz 的依据，不含客户问题、失效样品或失效现象。

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | SM2754 PLL 带宽設定 900KHz（封面） | 无分析内容 | — | 标题页；日期 2024.03.21；页脚含主控厂商标识 | — |
| 2 | SM2754 PLL 带宽設定 900KHz | 背景 / 设计依据 | SM2754 PLL、REFCLK | 三档带宽取舍：PLLBW 2.1MHz 为大带宽，有利于抑制电源噪声，前提是 REFCLK 干净（无 REFCLK 噪声或毛刺），适用于 MagV 环境或一般正常手机，可减少 MagV 平台压降或手机压测引入的电源噪声；PLLBW 900KHz 为正常带宽，可兼顾抑制电源噪声与 REFCLK 噪声/毛刺，但已知 MagV 测试平台 Read/Write 压降引入的电源噪声可能导致 Host RX 兼容性问题；PLLBW 500KHz 为小带宽，不利于抑制电源噪声、无法在 MagV 上测试，但可抵抗最大的 REFCLK 噪声或毛刺，通常用于 TFW 实验调试、收敛 Host REFCLK 相关问题。另述某些手机供电或 REFCLK 设计可能导致 REFCLK 噪声/毛刺，但并非全部是 Host AP 主控问题；REFCLK 问题通常随机且毛刺复现困难，即使证明是 Host 问题，手机主板软硬件也很难再修改；MagV 环境可控，若在 MagV 上出现异常可改为 Host 复验确认。**结论：SM2754 选择 PLL BW 900KHz 作为默认值，以避免意外的手机兼容性问题** | case.md、analysis/hypotheses.md、conclusion.md、evidence-index.md（E002、E003） |
| 3 | 电压变换时的频率响应 | 设计原理（框图 + 公式 + 波形） | PLL 环路、charge pump | PLL 框图（REFCLK → PFD → charge pump（I_P，UP/DN）→ LF → VCO → F_out，并含 ÷N 反馈）；公式 ω_c = (I_P·K_VCO)/(2π·N)·R1·C1/(C1+C2)；要点「To increase PLLBW = increase charge pump current I_P」「When charge pump current I_P increases, frequency F_out tracks faster at each REFCLK cycle」；瞬态响应曲线标注 Voltage 阶跃、small I_P / large I_P 两条 F_out 曲线；结论文字「PLL 带宽较大，因此 PLL 可以更快地重新对准参考时钟，从而减少受电源干扰的影响」 | evidence-index.md（E004/E008） |
| 4 | 电源噪声引入频偏(Fp-p)与 PLL 带宽的关系 | 测试数据 / 设计依据 | SM2754 PLL、VCO | VCO Frequency PSRR is 50ppm/mV (typical)；Free run 时频偏直接来自电源噪声；PLL tracking 时频偏为电源噪声与 PLL 响应的合成结果；PLL 带宽越大，观察到的频偏越小；HS fast auto mode 引入的电源噪声估计约 17mV；Host 对频偏的容忍度为 > 2000 ppm。数据表（Vddiq 均为 17 mVp-p）：Free-run 848 ppm；300 KHz 1144 ppm；2100 KHz 409 ppm | case.md、evidence-index.md（E005/E009） |
| 5 | PLL 带宽 900KHz 效應例 | 验证结果（眼图） | SM2754 HS-G1A Dev TX Jitter | PLL 带宽表示其低通滤波率。以 HS-G1A Dev TX Jitter 为例，PLL 带宽固定在 900KHz，从 REFCLK 输入端注入 100KHz 至 2400KHz 不同频率的 REFCLK 抖动，每个频率的抖动为 300mUI，可观察到滤波效应。结论：若 REFCLK 具有高于 1MHz 的高频噪声，此设置具有更好的抑制效果 | evidence-index.md（E006/E010） |
| 6 | PLL 带宽 2.1MHz 效應例 | 验证结果（眼图） | SM2754 HS-G1A Dev TX Jitter | 同样以 HS-G1A Dev TX Jitter 为例，PLL 带宽固定在 2.1MHz，从 REFCLK 输入端注入 100KHz 至 2400KHz 不同频率的 REFCLK 抖动，每个频率的抖动为 300mUI，可观察到滤波效应。结论：由于 PLL 带宽较大，REFCLK 的高频噪声会更多地引入到 Dev TX；若 REFCLK 毛刺存在，对系统可能不利 | evidence-index.md（E007/E011） |
| 7 | Thank You（商标与版权页） | 无分析内容 | — | 结束页；含主控厂商商标与版权声明（已按脱敏规则不复制版权文本） | — |