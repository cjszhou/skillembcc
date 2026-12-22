# 分片信息：UniPro / ufs-spec-unipro-v18-p1

- 规范短名：`UniPro`
- 规范版本：v1.8
- 适配 UFS 版本：UFS 3.1（与默认 UFS 4.1 不匹配，见下方警告）
- 分片：1/3
- 语料目录：`specs/unipro-v1.8/`（相对本 Skill 目录）
- 本分片章节数：105；图片数：94；图表描述数：94
- 元数据与目录：`_meta.yaml` 已按本分片裁剪（`chapters_converted` 只列本分片实际章节，并记录 `split` 信息）；`_document-map.md` 保留全文目录并加注拆分说明，实际文件以本文件为准
- 全局索引：`ufs-support-expert/specs/_index.md`

## 包含章节（105 个）

| # | 章节 | 标题 | 文件 | PDF页 | 图表数 |
|---|---|---|---|---|---|
| 1 | 1 | 1 Introduction | `ch-1-introduction.md` | 23-23 | 0 |
| 2 | 1.1-1.2 | 1.1 Scope ... 1.2 Purpose | `ch-1.1-1.2-scope.md` | 23-25 | 1 |
| 3 | 2 | 2 Terminology | `ch-2-terminology.md` | 25-25 | 0 |
| 4 | 2.1-2.4 | 2.1 Definitions ... 2.4 Acronyms | `ch-2.1-2.4-definitions.md` | 25-33 | 0 |
| 5 | 3-4 | 3 References ... 4 Architecture Overview (informative) | `ch-3-4-references.md` | 33-35 | 0 |
| 6 | 4.1-4.3 | 4.1 UniPro Layering ... 4.3 Service Access Points (SAP) | `ch-4.1-4.3-unipro-layering.md` | 35-36 | 1 |
| 7 | 4.3.1-4.3.3 | 4.3.1 Service Primitives ... 4.3.3 Data Flow Through the Stack | `ch-4.3.1-4.3.3-service-primitives.md` | 36-38 | 1 |
| 8 | 4.4 | 4.4 Signal Interfaces | `ch-4.4-signal-interfaces.md` | 38-38 | 0 |
| 9 | 4.4.1-4.4.3 | 4.4.1 CPort Signal Interface ... 4.4.3 T-MPI Interface for Testing (M-PHY Oriented) | `ch-4.4.1-4.4.3-cport-signal-interface.md` | 38-38 | 0 |
| 10 | 4.5-4.6 | 4.5 Protocol Data Units (PDU) ... 4.6 Physical Layer (L1) | `ch-4.5-4.6-protocol-data-units-pdu.md` | 38-39 | 0 |
| 11 | 4.6.1-4.6.5 | 4.6.1 M-PHY Technology ... 4.6.5 L1 Idles | `ch-4.6.1-4.6.5-m-phy-technology.md` | 39-42 | 0 |
| 12 | 4.7 | 4.7 PHY Adapter Layer (L1.5) | `ch-4.7-phy-adapter-layer-l1-5.md` | 42-42 | 0 |
| 13 | 4.7.1-4.7.4 | 4.7.1 L1.5 Multi-Lane Support ... 4.7.4 PACP frames as Used with M-PHY | `ch-4.7.1-4.7.4-l1-5-multi-lane-support.md` | 42-45 | 2 |
| 14 | 4.7.5-4.7.6 | 4.7.5 L1.5 Automatic Capability Discovery (M-PHY only) ... 4.7.6 PHY Testing | `ch-4.7.5-4.7.6-l1-5-automatic-capability-discovery-m-phy-only.md` | 45-46 | 0 |
| 15 | 4.8 | 4.8 Data Link Layer (L2) | `ch-4.8-data-link-layer-l2.md` | 46-46 | 0 |
| 16 | 4.8.1-4.8.2 | 4.8.1 L2 Data Frames ... 4.8.2 L2 Control Frames | `ch-4.8.1-4.8.2-l2-data-frames.md` | 46-47 | 4 |
| 17 | 4.8.3-4.8.5 | 4.8.3 L2 Retransmission on Errors ... 4.8.5 L2 Traffic Classes and Priorities | `ch-4.8.3-4.8.5-l2-retransmission-on-errors.md` | 47-48 | 0 |
| 18 | 4.9 | 4.9 Network Layer (L3) | `ch-4.9-network-layer-l3.md` | 48-48 | 0 |
| 19 | 4.9.1-4.9.2 | 4.9.1 L3 Packets ... 4.9.2 L3 Devices and DeviceIDs | `ch-4.9.1-4.9.2-l3-packets.md` | 48-49 | 1 |
| 20 | 4.10 | 4.10 Transport Layer (L4) | `ch-4.10-transport-layer-l4.md` | 49-49 | 0 |
| 21 | 4.10.1-4.10.5 | 4.10.1 L4 Connections ... 4.10.5 End-to-End Flow Control in L4 | `ch-4.10.1-4.10.5-l4-connections.md` | 49-51 | 1 |
| 22 | 4.10.6-4.10.7 | 4.10.6 CSD and CSV Mechanisms within a CPort ... 4.10.7 Test Features | `ch-4.10.6-4.10.7-csd-and-csv-mechanisms-within-a-cport.md` | 51-51 | 0 |
| 23 | 4.11 | 4.11 DME | `ch-4.11-dme.md` | 51-51 | 0 |
| 24 | 4.11.1-4.11.2 | 4.11.1 Control Attributes ... 4.11.2 Control Interfaces | `ch-4.11.1-4.11.2-control-attributes.md` | 51-52 | 0 |
| 25 | 4.12-4.13 | 4.12 Backward Compatibility ... 4.13 Supported Topologies | `ch-4.12-4.13-backward-compatibility.md` | 52-52 | 0 |
| 26 | 4.13.1-4.13.2 | 4.13.1 Point-to-Point Links ... 4.13.2 UniPro Networks | `ch-4.13.1-4.13.2-point-to-point-links.md` | 52-55 | 2 |
| 27 | 5 | 5 PHY Adapter Layer (L1.5) | `ch-5-phy-adapter-layer-l1-5.md` | 55-55 | 1 |
| 28 | 5.1-5.3 | 5.1 PHY Adapter Layer Service Functionality and Features ... 5.3 PA_SAP | `ch-5.1-5.3-phy-adapter-layer-service-functionality-and-features.md` | 55-56 | 0 |
| 29 | 5.3.1 | 5.3.1 Data Transfer Primitives | `ch-5.3.1-data-transfer-primitives.md` | 56-59 | 0 |
| 30 | 5.3.2 | 5.3.2 Control Primitives | `ch-5.3.2-control-primitives.md` | 59-63 | 0 |
| 31 | 5.3.3 | 5.3.3 Status Primitives | `ch-5.3.3-status-primitives.md` | 63-64 | 0 |
| 32 | 5.4 | 5.4 PA_LM_SAP | `ch-5.4-pa-lm-sap.md` | 64-64 | 0 |
| 33 | 5.4.1 | 5.4.1 Configuration Primitives | `ch-5.4.1-configuration-primitives.md` | 64-73 | 0 |
| 34 | 5.4.2 | 5.4.2 Control Primitives | `ch-5.4.2-control-primitives.md` | 73-82 | 0 |
| 35 | 5.5 | 5.5 Structure and Encoding of Protocol Data Units | `ch-5.5-structure-and-encoding-of-protocol-data-units.md` | 82-82 | 0 |
| 36 | 5.5.1-5.5.2 | 5.5.1 Data PA_PDU ... 5.5.2 Escaped Data PA_PDU | `ch-5.5.1-5.5.2-data-pa-pdu.md` | 82-83 | 6 |
| 37 | 5.6 | 5.6 Protocol Features | `ch-5.6-protocol-features.md` | 83-83 | 0 |
| 38 | 5.6.1-5.6.2 | 5.6.1 UniPro Link Management ... 5.6.2 Lane Distribution and Merging | `ch-5.6.1-5.6.2-unipro-link-management.md` | 83-86 | 4 |
| 39 | 5.6.3 | 5.6.3 Link Startup Sequence | `ch-5.6.3-link-startup-sequence.md` | 86-88 | 0 |
| 40 | 5.7 | 5.7 PHY Adapter to MPHY Interaction | `ch-5.7-phy-adapter-to-mphy-interaction.md` | 88-88 | 0 |
| 41 | 5.7.1-5.7.2 | 5.7.1 Data Transmission ... 5.7.2 PHY Control and Attributes | `ch-5.7.1-5.7.2-data-transmission.md` | 88-90 | 0 |
| 42 | 5.7.3 | 5.7.3 Symbol Translation | `ch-5.7.3-symbol-translation.md` | 90-97 | 3 |
| 43 | 5.7.4-5.7.6 | 5.7.4 Power State Mapping ... 5.7.6 Trigger Mapping | `ch-5.7.4-5.7.6-power-state-mapping.md` | 97-99 | 0 |
| 44 | 5.7.7 | 5.7.7 PA Control Protocol (PACP) | `ch-5.7.7-pa-control-protocol-pacp.md` | 99-110 | 13 |
| 45 | 5.7.8 | 5.7.8 Link Startup Sequence | `ch-5.7.8-link-startup-sequence.md` | 110-115 | 3 |
| 46 | 5.7.9-5.7.11 | 5.7.9 Capability Management ... 5.7.11 Lane Synchronization | `ch-5.7.9-5.7.11-capability-management.md` | 115-121 | 2 |
| 47 | 5.7.12 | 5.7.12 Link Configuration Procedure | `ch-5.7.12-link-configuration-procedure.md` | 121-137 | 5 |
| 48 | 5.7.13 | 5.7.13 PA Hibernate | `ch-5.7.13-pa-hibernate.md` | 137-141 | 2 |
| 49 | 5.7.14 | 5.7.14 PEER Attribute GET and SET | `ch-5.7.14-peer-attribute-get-and-set.md` | 141-143 | 0 |
| 50 | 5.7.15 | 5.7.15 PHY Testing | `ch-5.7.15-phy-testing.md` | 143-147 | 0 |
| 51 | 5.7.16 | 5.7.16 Physical Layer Requirements | `ch-5.7.16-physical-layer-requirements.md` | 147-147 | 0 |
| 52 | 5.8 | 5.8 Management Information Base and Protocol Constants | `ch-5.8-management-information-base-and-protocol-constants.md` | 147-148 | 0 |
| 53 | 5.8.1 | 5.8.1 PHY Adapter Common Attributes | `ch-5.8.1-phy-adapter-common-attributes.md` | 148-150 | 0 |
| 54 | 5.8.2 | 5.8.2 PHY Adapter M-PHY-Specific Attributes | `ch-5.8.2-phy-adapter-m-phy-specific-attributes.md` | 150-159 | 0 |
| 55 | 6 | 6 Data Link Layer (L2) | `ch-6-data-link-layer-l2.md` | 159-159 | 1 |
| 56 | 6.1-6.3 | 6.1 Data Link Layer Service Functionality and Features ... 6.3 DL_TCx_SAP | `ch-6.1-6.3-data-link-layer-service-functionality-and-features.md` | 159-160 | 0 |
| 57 | 6.3.1 | 6.3.1 Data Transfer Primitives | `ch-6.3.1-data-transfer-primitives.md` | 160-162 | 0 |
| 58 | 6.4 | 6.4 DL_LM_SAP | `ch-6.4-dl-lm-sap.md` | 162-162 | 0 |
| 59 | 6.4.1 | 6.4.1 Configuration Primitives | `ch-6.4.1-configuration-primitives.md` | 162-166 | 0 |
| 60 | 6.4.2 | 6.4.2 Control Primitives | `ch-6.4.2-control-primitives.md` | 166-171 | 0 |
| 61 | 6.4.3 | 6.4.3 Status Primitives | `ch-6.4.3-status-primitives.md` | 171-176 | 0 |
| 62 | 6.5 | 6.5 Structure and Encoding of Protocol Data Units | `ch-6.5-structure-and-encoding-of-protocol-data-units.md` | 176-177 | 1 |
| 63 | 6.5.1 | 6.5.1 Data Symbol | `ch-6.5.1-data-symbol.md` | 177-177 | 2 |
| 64 | 6.5.2 | 6.5.2 Control Symbol | `ch-6.5.2-control-symbol.md` | 177-179 | 1 |
| 65 | 6.5.3 | 6.5.3 Data Frames | `ch-6.5.3-data-frames.md` | 179-182 | 3 |
| 66 | 6.5.4 | 6.5.4 Control Frames | `ch-6.5.4-control-frames.md` | 182-183 | 2 |
| 67 | 6.6 | 6.6 Protocol Features | `ch-6.6-protocol-features.md` | 183-183 | 0 |
| 68 | 6.6.1-6.6.4 | 6.6.1 PDU Composition Feature ... 6.6.4 Arbitration Scheme | `ch-6.6.1-6.6.4-pdu-composition-feature.md` | 183-187 | 4 |
| 69 | 6.6.5-6.6.6 | 6.6.5 Change of Certain Link Properties ... 6.6.6 TCx Data Frame Transmission | `ch-6.6.5-6.6.6-change-of-certain-link-properties.md` | 187-188 | 1 |
| 70 | 6.6.7 | 6.6.7 Flow Control | `ch-6.6.7-flow-control.md` | 188-194 | 2 |
| 71 | 6.6.8 | 6.6.8 Acknowledgment Operation | `ch-6.6.8-acknowledgment-operation.md` | 194-198 | 1 |
| 72 | 6.6.9-6.6.11 | 6.6.9 AFCx Frame Transmission ... 6.6.11 Error Detection Mechanism | `ch-6.6.9-6.6.11-afcx-frame-transmission.md` | 198-200 | 2 |
| 73 | 6.6.12 | 6.6.12 PHY Initialization Condition | `ch-6.6.12-phy-initialization-condition.md` | 200-201 | 0 |
| 74 | 6.7 | 6.7 Data Link Layer Initialization | `ch-6.7-data-link-layer-initialization.md` | 201-202 | 1 |
| 75 | 6.8 | 6.8 Management Information Base and Protocol Constants | `ch-6.8-management-information-base-and-protocol-constants.md` | 202-209 | 0 |
| 76 | 7 | 7 Network Layer (L3) | `ch-7-network-layer-l3.md` | 209-209 | 1 |
| 77 | 7.1-7.6 | 7.1 Network Layer Service Functionality and Features ... 7.6 N_TCx_SAP | `ch-7.1-7.6-network-layer-service-functionality-and-features.md` | 209-213 | 3 |
| 78 | 7.6.1 | 7.6.1 Data Transfer Primitives | `ch-7.6.1-data-transfer-primitives.md` | 213-217 | 0 |
| 79 | 7.7 | 7.7 N_LM_SAP | `ch-7.7-n-lm-sap.md` | 217-217 | 0 |
| 80 | 7.7.1 | 7.7.1 Configuration Primitives | `ch-7.7.1-configuration-primitives.md` | 217-221 | 0 |
| 81 | 7.7.2 | 7.7.2 Control Primitives | `ch-7.7.2-control-primitives.md` | 221-225 | 0 |
| 82 | 7.7.3 | 7.7.3 Status Primitives | `ch-7.7.3-status-primitives.md` | 225-226 | 0 |
| 83 | 7.8 | 7.8 Structure and Encoding of Network Protocol Data Units | `ch-7.8-structure-and-encoding-of-network-protocol-data-units.md` | 226-226 | 0 |
| 84 | 7.8.1 | 7.8.1 Data N_PDUs | `ch-7.8.1-data-n-pdus.md` | 226-226 | 1 |
| 85 | 7.8.2 | 7.8.2 N_PDU Fields | `ch-7.8.2-n-pdu-fields.md` | 226-228 | 0 |
| 86 | 7.8.3 | 7.8.3 Relationship of N_PDU Type Selection and Service Primitive Usage | `ch-7.8.3-relationship-of-n-pdu-type-selection-and-service-primitive-usage.md` | 228-228 | 0 |
| 87 | 7.9 | 7.9 Protocol Features | `ch-7.9-protocol-features.md` | 228-228 | 0 |
| 88 | 7.9.1-7.9.4 | 7.9.1 N_PDU Composition Feature ... 7.9.4 Discard N_PDU Feature | `ch-7.9.1-7.9.4-n-pdu-composition-feature.md` | 228-230 | 2 |
| 89 | 7.10-7.14 | 7.10 Packet Transmission ... 7.14 Management Information Base and Protocol Constants | `ch-7.10-7.14-packet-transmission.md` | 230-233 | 0 |
| 90 | 8 | 8 Transport Layer (L4) | `ch-8-transport-layer-l4.md` | 233-233 | 1 |
| 91 | 8.1-8.8 | 8.1 Transport Layer Service Functionality and Features ... 8.8 T_CO_SAP | `ch-8.1-8.8-transport-layer-service-functionality-and-features.md` | 233-237 | 2 |
| 92 | 8.8.1 | 8.8.1 Data Transfer Primitives | `ch-8.8.1-data-transfer-primitives.md` | 237-242 | 0 |
| 93 | 8.9 | 8.9 T_LM_SAP | `ch-8.9-t-lm-sap.md` | 242-242 | 0 |
| 94 | 8.9.1 | 8.9.1 Configuration Primitives | `ch-8.9.1-configuration-primitives.md` | 242-247 | 0 |
| 95 | 8.9.2 | 8.9.2 Control Primitives | `ch-8.9.2-control-primitives.md` | 247-251 | 0 |
| 96 | 8.9.3 | 8.9.3 Status Primitives | `ch-8.9.3-status-primitives.md` | 251-253 | 0 |
| 97 | 8.10 | 8.10 Structure and Encoding of Transport Protocol Data Units | `ch-8.10-structure-and-encoding-of-transport-protocol-data-units.md` | 253-253 | 0 |
| 98 | 8.10.1 | 8.10.1 Data T_PDUs | `ch-8.10.1-data-t-pdus.md` | 253-254 | 1 |
| 99 | 8.10.2 | 8.10.2 T_PDU Fields | `ch-8.10.2-t-pdu-fields.md` | 254-256 | 0 |
| 100 | 8.10.3-8.10.9 | 8.10.3 Connection Management Feature ... 8.10.9 Header Format Analysis Feature | `ch-8.10.3-8.10.9-connection-management-feature.md` | 256-260 | 4 |
| 101 | 8.10.10 | 8.10.10 Explicit Flow Control Features | `ch-8.10.10-explicit-flow-control-features.md` | 260-267 | 5 |
| 102 | 8.10.11-8.10.13 | 8.10.11 CPort Safety Valve ... 8.10.13 Discard T_PDU Feature | `ch-8.10.11-8.10.13-cport-safety-valve.md` | 267-268 | 0 |
| 103 | 8.11-8.14 | 8.11 Segment Transmission ... 8.14 UniPro Test Feature | `ch-8.11-8.14-segment-transmission.md` | 268-271 | 1 |
| 104 | 8.14.1-8.14.2 | 8.14.1 Algorithm for Discovering the Test Feature Instances in a DUT (informative) ... 8.14.2 Configuration Primitives | `ch-8.14.1-8.14.2-algorithm-for-discovering-the-test-feature-instances-in-a-dut-informative.md` | 271-272 | 0 |
| 105 | 8.14.3 | 8.14.3 Traffic Generator (TstSrc) | `ch-8.14.3-traffic-generator-tstsrc.md` | 272-275 | 1 |

## 同规范其他分片

| Skill | 分片 | 覆盖章节 | 章节数 |
|---|---|---|---|
| `ufs-spec-unipro-v18-p2` | 2/3 | 8.14.4 – D.1.1 | 38 |
| `ufs-spec-unipro-v18-p3` | 3/3 | D.1.2 – Annex F-G | 20 |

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
- `fig-73.png`
- `fig-74.png`
- `fig-75.png`
- `fig-76.png`
- `fig-77.png`
- `fig-78.png`
- `fig-79.png`
- `fig-8.png`
- `fig-80.png`
- `fig-81.png`
- `fig-82.png`
- `fig-83.png`
- `fig-84.png`
- `fig-85.png`
- `fig-86.png`
- `fig-87.png`
- `fig-88.png`
- `fig-89.png`
- `fig-9.png`
- `fig-90.png`
- `fig-91.png`
- `fig-92.png`
- `fig-93.png`
- `fig-94.png`
