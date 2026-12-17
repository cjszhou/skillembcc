# FA-2026-004 证据索引

来源文件：`downloads/SM2754 PLLBW.pdf`（共 7 页，2024.03.21）

> **文档性质：设计说明（design note），不是失效分析报告。** 本索引登记的是「PLL 带宽默认值选型依据」类证据，不含失效证据。
> 状态取值仅用：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`。

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | p1 | 文字 | `SM2754` | — | 封面标题「SM2754 PLL 带宽設定 900KHz」，日期 2024.03.21 | 文档主题与日期 | 【分析推断】 |
| E002 | p2 | 文字 | `SM2754` PLL、REFCLK | 设计权衡说明 | PLLBW 2.1MHz 为大带宽，有利于抑制电源噪声，前提是 REFCLK 干净、没有 REFCLK 噪声或毛刺；适用于 MagV 环境或一般正常手机，可减少 MagV 平台压降或手机压测引入的电源噪声。PLLBW 900KHz 为正常带宽，可以兼顾抑制电源噪声和 REFCLK 噪声或毛刺；但已知 MagV 测试平台的 Read/Write 压降引入的电源噪声，可能会导致 Host RX 兼容性问题。PLLBW 500KHz 为小带宽，不利于抑制电源噪声、无法在 MagV 上测试；但小带宽可以抵抗最大的 REFCLK 噪声或毛刺，通常用于 TFW 实验调试、收敛 Host REFCLK 相关问题 | 给出三档带宽的取舍关系与各自适用场景 | 【分析推断】 |
| E003 | p2 | 文字 | `SM2754` | 设计结论 | 某些手机的供电或 REFCLK 时钟设计可能会导致 REFCLK 噪声或毛刺，但并非全部是 Host AP 主控问题；一旦出现 REFCLK 问题通常是随机的，且复现毛刺问题具有难度；即使证明是 Host 问题，手机主板的软硬件也很难再进行修改；相比之下 MagV 环境是可控的，若在 MagV 上出现「900MHz相容問題片」【待确认】，可以改为 Host 复验以确认实际没有问题。**因此 SM2754 选择 PLL BW 900KHz 作为默认值，以避免意外的手机兼容性问题** | 原报告给出的默认值选定理由 | 【分析推断】 |
| E004 | p3 | 图像（框图+公式+波形） | PLL 环路 | 原理说明 | PLL 框图：REFCLK → PFD → charge pump（I_P、UP/DN）→ LF → VCO → F_out，含 ÷N 反馈支路；公式 ω_c = (I_P·K_VCO)/(2π·N)·R1·C1/(C1+C2)；要点「To increase PLLBW = increase charge pump current I_P」「When charge pump current I_P increases, frequency F_out tracks faster at each REFCLK cycle」；瞬态响应曲线标注 Voltage 阶跃与 small I_P / large I_P 两条 F_out 响应曲线；页面文字结论「PLL 带宽较大，因此 PLL 可以更快地重新对准参考时钟，从而减少受电源干扰的影响」 | 解释带宽增大的电路实现方式（增大 charge pump 电流）与对电源干扰的抑制机理 | 【分析推断】 |
| E005 | p4 | 文字+表格 | `SM2754` VCO / PLL | 电源噪声-频偏关系量测（典型值） | VCO Frequency PSRR is 50ppm/mV (typical)；Free run 时频偏直接来自电源噪声；PLL tracking 时频偏为电源噪声与 PLL 响应的合成结果；PLL 带宽越大，观察到的频偏越小；HS fast auto mode 引入的电源噪声估计约 17mV；Host 对频偏的容忍度为 > 2000 ppm。数据表：Vddiq 均为 17 mVp-p 时，Free-run 848 ppm、300 KHz 1144 ppm、2100 KHz 409 ppm | 以典型值量化「带宽越大频偏越小」，并说明 17mV 电源噪声下的频偏仍远低于 Host 的 2000 ppm 容忍度 | 【实测现象】 |
| E006 | p5 | 图像（眼图） | `SM2754` HS-G1A Dev TX | 抖动注入 + 眼图观测（PLL 带宽固定 900KHz） | PLL 带宽固定为 900KHz，从 REFCLK 输入端注入 100KHz 至 2400KHz 不同频率的 REFCLK 抖动，每个频率抖动 300mUI；页面以 8 张眼图（100KHz、200KHz、400KHz、600KHz、1000KHz、1600KHz、2000KHz、2400KHz）呈现滤波效应 | 报告结论：可观察到滤波效应；若 REFCLK 具有高于 1MHz 的高频噪声，则 900KHz 设置具有更好的抑制效果 | 【实测现象】 |
| E007 | p6 | 图像（眼图） | `SM2754` HS-G1A Dev TX | 抖动注入 + 眼图观测（PLL 带宽固定 2.1MHz） | PLL 带宽固定为 2.1MHz，同样从 REFCLK 输入端注入 100KHz 至 2400KHz 不同频率的 REFCLK 抖动，每个频率抖动 300mUI；页面以 8 张眼图（频点与 p5 相同）呈现滤波效应 | 报告结论：由于 PLL 带宽较大，REFCLK 的高频噪声会更多地引入到 Dev TX；若 REFCLK 毛刺存在，对系统可能不利 | 【实测现象】 |
| E008 | p3（图 `evidence/images/page-003-diagram.png`） | 图像（已保留） | PLL 环路 | 框图 / 公式 / 波形 | 【已人工核对整页渲染图】上半部为 PLL Diagram 框图（PFD、UP/DN 电流源 I_P、LF、VCO、÷N）；左侧公式 ω_c=(I_P·K_VCO)/(2π·N)·R1·C1/(C1+C2)；下半部为「Transient Response of PLL Frequency」，横轴未标注单位，纵轴标注 Voltage 与 F_out，两条曲线分别以引线标注 small I_P（波动幅度大）与 large I_P（更平缓），并有引线指向 F_out 抖动区 | 用于说明增大 charge pump 电流即增大 PLLBW，进而更快跟踪参考时钟 | 【分析推断】 |
| E009 | p4（图 `evidence/images/page-004-table.png`） | 图像（已保留） | `SM2754` VCO / PLL | 数据表 | 【已人工核对整页渲染图】表格表头为 PLL BW / Vddiq mVp-p / Fp-p (Typ) / Note，四行依次为 Free-run 17 848 ppm、300 KHz 17 1144 ppm、2100 KHz 17 409 ppm，Note 列全为空；与 E005 数值一致 | 量化带宽-频偏关系 | 【实测现象】 |
| E010 | p5（图 `evidence/images/page-005-waveform.png`） | 图像（已保留） | `SM2754` HS-G1A Dev TX | 眼图（8 个频点） | 【已人工核对整页渲染图】8 张示波器眼图，上排标注 100KHz / 200KHz / 400KHz / 600KHz，下排标注 1000KHz / 1600KHz / 2000KHz / 2400KHz；每张图含黄色差分波形与眼图张开度显示（彩色眼图），各图均带示波器测量栏（数值过小，不可靠读取，未转录） | 用于展示 900KHz 带宽下高频 REFCLK 抖动的抑制效果 | 【实测现象】 |
| E011 | p6（图 `evidence/images/page-006-waveform.png`） | 图像（已保留） | `SM2754` HS-G1A Dev TX | 眼图（8 个频点） | 【已人工核对整页渲染图】8 张示波器眼图，频点标注与 E010 相同（100KHz~2400KHz）；眼图张开度随注入频率升高而收窄（2000KHz、2400KHz 图内可见明显塌陷/交叉加重）；页面右下角为字母「n」水印而非主控厂商标识 | 用于展示 2.1MHz 带宽下 REFCLK 高频噪声更多引入 Dev TX 的不利影响 | 【实测现象】 |

## 未发现异常的适用范围说明

本文未做任何「未发现异常」的检测型结论。E005/E006/E007 均为在特定条件（HS fast auto mode 约 17mV 电源噪声；HS-G1A Dev TX Jitter；REFCLK 注入 100KHz~2400KHz、每频点 300mUI）下的典型值/眼图观察，**不能外推为「SM2754 在所有电源噪声与所有 REFCLK 条件下均无问题」**。

## 保留图片清单（与上表一一对应）

| 图片文件 | 对应 Evidence ID | 来源页 | 对象别名 | 检测方法 | 是否人工核对 |
|---|---|---|---|---|---|
| `evidence/images/page-003-diagram.png` | E008 | p3 | PLL 环路 | diagram（PLL 框图 + 瞬态响应波形） | 是 |
| `evidence/images/page-004-table.png` | E009 | p4 | `SM2754` VCO / PLL | table（Fp-p 数据表） | 是 |
| `evidence/images/page-005-waveform.png` | E010 | p5 | HS-G1A Dev TX（PLLBW 900KHz） | waveform（8 张抖动眼图） | 是 |
| `evidence/images/page-006-waveform.png` | E011 | p6 | HS-G1A Dev TX（PLLBW 2.1MHz） | waveform（8 张抖动眼图） | 是 |

> 未保留页面说明：p1（封面）、p2（纯文字设计依据页，内容已完整转录至 `_report-map.md`、`case.md` 与 `conclusion.md`）、p7（Thank You 商标与版权页）无独立图像证据，未保留。