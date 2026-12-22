# 分片信息：M-PHY / ufs-spec-mphy-v5

- 规范短名：`M-PHY`
- 规范版本：v5.0
- 适配 UFS 版本：UFS 4.1
- 分片：1/1
- 语料目录：`specs/mphy-v5.0/`（相对本 Skill 目录）
- 本分片章节数：85；图片数：72；图表描述数：72
- 元数据与目录：`_meta.yaml` 已按本分片裁剪（`chapters_converted` 只列本分片实际章节，并记录 `split` 信息）；`_document-map.md` 保留全文目录并加注拆分说明，实际文件以本文件为准
- 全局索引：`ufs-support-expert/specs/_index.md`

## 包含章节（85 个）

| # | 章节 | 标题 | 文件 | PDF页 | 图表数 |
|---|---|---|---|---|---|
| 1 | 1 | 1 Introduction | `ch-1-introduction.md` | 21-21 | 0 |
| 2 | 1.1-1.2 | 1.1 Scope ... 1.2 Purpose | `ch-1.1-1.2-scope.md` | 21-23 | 0 |
| 3 | 2.1-2.4 | 2.1 Use of Special Terms ... 2.4 Acronyms | `ch-2.1-2.4-use-of-special-terms.md` | 23-27 | 0 |
| 4 | 3-4 | 3 References ... 4 Architecture and Operation | `ch-3-4-references.md` | 27-29 | 0 |
| 5 | 4.1-4.2 | 4.1 PIN, LINE, LANE, SUB-LINK, LINK, and M-PORT ... 4.2 LINE States | `ch-4.1-4.2-pin-line-lane-sub-link-link-and-m-port.md` | 29-31 | 1 |
| 6 | 4.2.1-4.2.2 | 4.2.1 Termination Scheme ... 4.2.2 Signal Amplitudes | `ch-4.2.1-4.2.2-termination-scheme.md` | 31-32 | 1 |
| 7 | 4.3 | 4.3 Signaling Schemes | `ch-4.3-signaling-schemes.md` | 32-32 | 0 |
| 8 | 4.3.1-4.3.2 | 4.3.1 Non-Return-to-Zero (NRZ) ... 4.3.2 Pulse Width Modulation | `ch-4.3.1-4.3.2-non-return-to-zero-nrz.md` | 32-33 | 1 |
| 9 | 4.4-4.5 | 4.4 Overview of Concept, Features, and Options ... 4.5 Line Coding | `ch-4.4-4.5-overview-of-concept-features-and-options.md` | 33-35 | 1 |
| 10 | 4.5.1-4.5.2 | 4.5.1 Data Symbols ... 4.5.2 Control Symbols | `ch-4.5.1-4.5.2-data-symbols.md` | 35-39 | 0 |
| 11 | 4.5.3-4.5.4 | 4.5.3 Running Disparity ... 4.5.4 Bit Order and Binary Value | `ch-4.5.3-4.5.4-running-disparity.md` | 39-41 | 1 |
| 12 | 4.6 | 4.6 State Machines | `ch-4.6-state-machines.md` | 41-42 | 0 |
| 13 | 4.6.1-4.6.3 | 4.6.1 State Machine for a Type-I MODULE ... 4.6.3 State Machine Structure and State Categories | `ch-4.6.1-4.6.3-state-machine-for-a-type-i-module.md` | 42-47 | 4 |
| 14 | 4.7 | 4.7 FSM State Descriptions | `ch-4.7-fsm-state-descriptions.md` | 47-47 | 0 |
| 15 | 4.7.1 | 4.7.1 SAVE States | `ch-4.7.1-save-states.md` | 47-53 | 3 |
| 16 | 4.7.2 | 4.7.2 BURST States | `ch-4.7.2-burst-states.md` | 53-64 | 3 |
| 17 | 4.7.3 | 4.7.3 BURST MODEs and GEARs | `ch-4.7.3-burst-modes-and-gears.md` | 64-67 | 1 |
| 18 | 4.7.4 | 4.7.4 BREAK States | `ch-4.7.4-break-states.md` | 67-69 | 1 |
| 19 | 4.8 | 4.8 Configuration | `ch-4.8-configuration.md` | 69-69 | 0 |
| 20 | 4.8.1-4.8.2 | 4.8.1 Conceptual Configuration Process ... 4.8.2 Configuration Parameters | `ch-4.8.1-4.8.2-conceptual-configuration-process.md` | 69-71 | 1 |
| 21 | 4.9-4.10 | 4.9 Multiple LANE Provisions ... 4.10 Test Modes | `ch-4.9-4.10-multiple-lane-provisions.md` | 71-72 | 0 |
| 22 | 4.10.1 | 4.10.1 LOOPBACK Mode | `ch-4.10.1-loopback-mode.md` | 72-74 | 1 |
| 23 | 4.11 | 4.11 Eye Monitor | `ch-4.11-eye-monitor.md` | 74-74 | 0 |
| 24 | 4.11.1-4.11.2 | 4.11.1 RX_EYEMON_Start Control ... 4.11.2 Clear Results | `ch-4.11.1-4.11.2-rx-eyemon-start-control.md` | 74-75 | 0 |
| 25 | 5 | 5 Electrical Characteristics | `ch-5-electrical-characteristics.md` | 75-76 | 0 |
| 26 | 5.1 | 5.1 M-TX Characteristics | `ch-5.1-m-tx-characteristics.md` | 76-76 | 0 |
| 27 | 5.1.1 | 5.1.1 Common M-TX Characteristics | `ch-5.1.1-common-m-tx-characteristics.md` | 76-89 | 8 |
| 28 | 5.1.2 | 5.1.2 HS-TX Characteristics | `ch-5.1.2-hs-tx-characteristics.md` | 89-102 | 7 |
| 29 | 5.1.3-5.1.4 | 5.1.3 PWM-TX Characteristics ... 5.1.4 SYS-TX Characteristics | `ch-5.1.3-5.1.4-pwm-tx-characteristics.md` | 102-107 | 1 |
| 30 | 5.2 | 5.2 M-RX Characteristics | `ch-5.2-m-rx-characteristics.md` | 107-107 | 0 |
| 31 | 5.2.1 | 5.2.1 Common M-RX Characteristics | `ch-5.2.1-common-m-rx-characteristics.md` | 107-115 | 6 |
| 32 | 5.2.2 | 5.2.2 HS-RX Characteristics | `ch-5.2.2-hs-rx-characteristics.md` | 115-126 | 5 |
| 33 | 5.2.3-5.2.4 | 5.2.3 PWM-RX Characteristics ... 5.2.4 SYS-RX Characteristics | `ch-5.2.3-5.2.4-pwm-rx-characteristics.md` | 126-129 | 1 |
| 34 | 5.2.5 | 5.2.5 SQ-RX Characteristics | `ch-5.2.5-sq-rx-characteristics.md` | 129-133 | 1 |
| 35 | 5.3 | 5.3 PIN Characteristics | `ch-5.3-pin-characteristics.md` | 133-133 | 0 |
| 36 | 5.3.1-5.3.5 | 5.3.1 PIN Capacitance ... 5.3.5 PIN Parameters | `ch-5.3.1-5.3.5-pin-capacitance.md` | 133-135 | 0 |
| 37 | 6 | 6 Electrical Interconnect (Informative) | `ch-6-electrical-interconnect-informative.md` | 135-135 | 1 |
| 38 | 6.1-6.3 | 6.1 Line Characteristics ... 6.3 Methodology Guidance for Validating a LANE | `ch-6.1-6.3-line-characteristics.md` | 135-136 | 0 |
| 39 | 6.3.1-6.3.2 | 6.3.1 Interconnect S-parameters Extraction ... 6.3.2 Simulation Environment Setup | `ch-6.3.1-6.3.2-interconnect-s-parameters-extraction.md` | 136-139 | 2 |
| 40 | 7 | 7 The Protocol Interface | `ch-7-the-protocol-interface.md` | 139-140 | 1 |
| 41 | 7.1-7.2 | 7.1 Service Primitive Naming Convention ... 7.2 M-TX-DATA and M-RX-DATA SAP | `ch-7.1-7.2-service-primitive-naming-convention.md` | 140-143 | 0 |
| 42 | 7.2.1-7.2.2 | 7.2.1 M-LANE-SYMBOL.request ... 7.2.2 M-LANE-SYMBOL.indication | `ch-7.2.1-7.2.2-m-lane-symbol-request.md` | 143-146 | 0 |
| 43 | 7.2.3-7.2.6 | 7.2.3 M-LANE-SYMBOL.confirm ... 7.2.6 M-LANE-PREPARE.confirm | `ch-7.2.3-7.2.6-m-lane-symbol-confirm.md` | 146-149 | 0 |
| 44 | 7.2.7-7.2.10 | 7.2.7 M-LANE-SYNC.request ... 7.2.10 M-LANE-BurstEnd.indication | `ch-7.2.7-7.2.10-m-lane-sync-request.md` | 149-151 | 0 |
| 45 | 7.2.11-7.2.13 | 7.2.11 M-LANE-BurstEnd.confirm ... 7.2.13 M-LANE-SaveState.indication | `ch-7.2.11-7.2.13-m-lane-burstend-confirm.md` | 151-153 | 0 |
| 46 | 7.2.14-7.2.16 | 7.2.14 M-LANE-MRXSaveState.indication ... 7.2.16 M-LANE-AdaptStart.confirm | `ch-7.2.14-7.2.16-m-lane-mrxsavestate-indication.md` | 153-154 | 0 |
| 47 | 7.2.17-7.2.18 | 7.2.17 M-LANE-AdaptComplete.indication ... 7.2.18 Sequence of Service Primitives | `ch-7.2.17-7.2.18-m-lane-adaptcomplete-indication.md` | 154-156 | 1 |
| 48 | 7.3 | 7.3 M-TX-CTRL SAP and M-RX-CTRL SAP | `ch-7.3-m-tx-ctrl-sap-and-m-rx-ctrl-sap.md` | 156-158 | 0 |
| 49 | 7.3.1-7.3.4 | 7.3.1 M-CTRL-CFGGET.request ... 7.3.4 M-CTRL-CFGSET.confirm | `ch-7.3.1-7.3.4-m-ctrl-cfgget-request.md` | 158-160 | 0 |
| 50 | 7.3.5-7.3.8 | 7.3.5 M-CTRL-CFGREADY.request ... 7.3.8 M-CTRL-RESET.confirm | `ch-7.3.5-7.3.8-m-ctrl-cfgready-request.md` | 160-162 | 0 |
| 51 | 7.3.9-7.3.12 | 7.3.9 M-CTRL-LINERESET.request ... 7.3.12 Sequence of Service Primitives | `ch-7.3.9-7.3.12-m-ctrl-linereset-request.md` | 162-165 | 1 |
| 52 | 7.4 | 7.4 M-TX and M-RX Attributes | `ch-7.4-m-tx-and-m-rx-attributes.md` | 165-189 | 0 |
| 53 | Annex A | Annex A Signaling Interface Description (normative) | `ch-Annex A-annex-a-signaling-interface-description-normative.md` | 189-189 | 0 |
| 54 | A.1-A.2 | A.1 One Hot Coding of Control Symbols ... A.2 The M-RX Signaling Interface | `ch-A.1-A.2-one-hot-coding-of-control-symbols.md` | 189-190 | 1 |
| 55 | A.2.1 | A.2.1 M-RX Signal Description | `ch-A.2.1-m-rx-signal-description.md` | 190-198 | 1 |
| 56 | A.3 | A.3 The M-TX Signaling Interface | `ch-A.3-the-m-tx-signaling-interface.md` | 198-198 | 1 |
| 57 | A.3.1 | A.3.1 M-TX Signal Description | `ch-A.3.1-m-tx-signal-description.md` | 198-205 | 1 |
| 58 | A.4 | A.4 Interface Usage Examples | `ch-A.4-interface-usage-examples.md` | 205-205 | 1 |
| 59 | A.4.1 | A.4.1 Attribute Read from Effective Configuration | `ch-A.4.1-attribute-read-from-effective-configuration.md` | 205-206 | 2 |
| 60 | A.4.2 | A.4.2 Attribute Write to Shadow Memory and Effective Configuration | `ch-A.4.2-attribute-write-to-shadow-memory-and-effective-configuration.md` | 206-207 | 2 |
| 61 | A.4.3 | A.4.3 Effective Configuration Single-step Update and Local RESET | `ch-A.4.3-effective-configuration-single-step-update-and-local-reset.md` | 207-208 | 2 |
| 62 | A.4.4 | A.4.4 Received LINE-RESET | `ch-A.4.4-received-line-reset.md` | 208-209 | 2 |
| 63 | A.4.5 | A.4.5 HS Data Reception with 20-bit RX_Symbol Bus | `ch-A.4.5-hs-data-reception-with-20-bit-rx-symbol-bus.md` | 209-211 | 2 |
| 64 | A.4.6 | A.4.6 TX_LineReset Behavior | `ch-A.4.6-tx-linereset-behavior.md` | 211-212 | 2 |
| 65 | A.4.7 | A.4.7 HS Transmission on 20-bit TX_Symbol Bus with Data Throttled by Protocol Layer | `ch-A.4.7-hs-transmission-on-20-bit-tx-symbol-bus-with-data-throttled-by-protocol-layer.md` | 212-214 | 2 |
| 66 | A.4.8 | A.4.8 HS Transmission on 20-bit TX_Symbol Bus with Data Throttled by M-TX | `ch-A.4.8-hs-transmission-on-20-bit-tx-symbol-bus-with-data-throttled-by-m-tx.md` | 214-215 | 1 |
| 67 | Annex B | Annex B Recommended Test Functionality (informative) | `ch-Annex B-annex-b-recommended-test-functionality-informative.md` | 215-216 | 1 |
| 68 | B.1 | B.1 Test Pattern Generation | `ch-B.1-test-pattern-generation.md` | 216-216 | 1 |
| 69 | B.1.1-B.1.4 | B.1.1 General Transmitter Test Approach ... B.1.4 Continuous vs. Burst Modes | `ch-B.1.1-B.1.4-general-transmitter-test-approach.md` | 216-217 | 1 |
| 70 | B.1.5-B.1.6 | B.1.5 Disconnect ... B.1.6 Configuration | `ch-B.1.5-B.1.6-disconnect.md` | 217-219 | 0 |
| 71 | B.2 | B.2 Test Pattern Verification | `ch-B.2-test-pattern-verification.md` | 219-219 | 0 |
| 72 | B.2.1-B.2.4 | B.2.1 General Receiver Test Approach ... B.2.4 Receiver Configuration – Termination | `ch-B.2.1-B.2.4-general-receiver-test-approach.md` | 219-221 | 0 |
| 73 | B.3 | B.3 Interoperability Testing | `ch-B.3-interoperability-testing.md` | 221-223 | 0 |
| 74 | Annex C | Annex C SI Dithering (informative) | `ch-Annex C-annex-c-si-dithering-informative.md` | 223-223 | 1 |
| 75 | C.1 | C.1 Dither Method | `ch-C.1-dither-method.md` | 223-224 | 1 |
| 76 | C.1.1 | C.1.1 Dither Magnitude | `ch-C.1.1-dither-magnitude.md` | 224-225 | 0 |
| 77 | Annex D | Annex D Setting of Attributes Values (informative) | `ch-Annex D-annex-d-setting-of-attributes-values-informative.md` | 225-226 | 0 |
| 78 | D.1-D.2 | D.1 Attribute Pair Matching for MODULEs of a LANE ... D.2 Attribute Values Changed with LANE Speed Setting | `ch-D.1-D.2-attribute-pair-matching-for-modules-of-a-lane.md` | 226-227 | 0 |
| 79 | D.2.1-D.2.2 | D.2.1 Intra-MODE GEAR Change ... D.2.2 Inter-MODE Gear Change | `ch-D.2.1-D.2.2-intra-mode-gear-change.md` | 227-228 | 0 |
| 80 | D.3 | D.3 Interpretation of Certain Attributes | `ch-D.3-interpretation-of-certain-attributes.md` | 228-228 | 0 |
| 81 | D.3.1-D.3.2 | D.3.1 TX_PWM_BURST_Closure_Extension ... D.3.2 M-TX and M-RX Polarity Control | `ch-D.3.1-D.3.2-tx-pwm-burst-closure-extension.md` | 228-229 | 0 |
| 82 | Annex E | Annex E Guidance for Protocols on Managing LANE-to-LANE Skew (informative) | `ch-Annex E-annex-e-guidance-for-protocols-on-managing-lane-to-lane-skew-informative.md` | 229-233 | 1 |
| 83 | Annex F | Annex F Guidance for Protocols on Managing ADAPT Sub-State and RX Equalization (informative) | `ch-Annex F-annex-f-guidance-for-protocols-on-managing-adapt-sub-state-and-rx-equalization-informative.md` | 233-233 | 0 |
| 84 | F.1-F.4 | F.1 When to Use ADAPT ... F.4 ADAPT Sequence | `ch-F.1-F.4-when-to-use-adapt.md` | 233-235 | 3 |
| 85 | Annex G | Annex G Eye Monitor Sequence Examples | `ch-Annex G-annex-g-eye-monitor-sequence-examples.md` | 235-236 | 2 |

## 同规范其他分片

| Skill | 分片 | 覆盖章节 | 章节数 |
|---|---|---|---|
| （无，本规范全文在本 Skill） | - | - | - |

## 本分片图片原件

- `fig-1.png`
- `fig-10.png`
- `fig-11.png`
- `fig-12.png`
- `fig-13.png`
- `fig-14.png`
- `fig-15.png`
- `fig-16.png`
- `fig-17.png`
- `fig-18.png`
- `fig-19.png`
- `fig-2.png`
- `fig-20.png`
- `fig-21.png`
- `fig-22.png`
- `fig-23.png`
- `fig-24.png`
- `fig-25.png`
- `fig-26.png`
- `fig-27.png`
- `fig-28.png`
- `fig-29.png`
- `fig-3.png`
- `fig-30.png`
- `fig-31.png`
- `fig-32.png`
- `fig-33.png`
- `fig-34.png`
- `fig-35.png`
- `fig-36.png`
- `fig-37.png`
- `fig-38.png`
- `fig-39.png`
- `fig-4.png`
- `fig-40.png`
- `fig-41.png`
- `fig-42.png`
- `fig-43.png`
- `fig-44.png`
- `fig-45.png`
- `fig-46.png`
- `fig-47.png`
- `fig-48.png`
- `fig-49.png`
- `fig-5.png`
- `fig-50.png`
- `fig-51.png`
- `fig-52.png`
- `fig-53.png`
- `fig-54.png`
- `fig-55.png`
- `fig-56.png`
- `fig-57.png`
- `fig-58.png`
- `fig-59.png`
- `fig-6.png`
- `fig-60.png`
- `fig-61.png`
- `fig-62.png`
- `fig-63.png`
- `fig-64.png`
- `fig-65.png`
- `fig-66.png`
- `fig-67.png`
- `fig-68.png`
- `fig-69.png`
- `fig-7.png`
- `fig-70.png`
- `fig-71.png`
- `fig-72.png`
- `fig-8.png`
- `fig-9.png`
