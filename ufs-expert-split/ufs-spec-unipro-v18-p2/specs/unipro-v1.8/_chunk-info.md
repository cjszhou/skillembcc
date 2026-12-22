# 分片信息：UniPro / ufs-spec-unipro-v18-p2

- 规范短名：`UniPro`
- 规范版本：v1.8
- 适配 UFS 版本：UFS 3.1（与默认 UFS 4.1 不匹配，见下方警告）
- 分片：2/3
- 语料目录：`specs/unipro-v1.8/`（相对本 Skill 目录）
- 本分片章节数：38；图片数：50；图表描述数：50
- 元数据与目录：`_meta.yaml` 已按本分片裁剪（`chapters_converted` 只列本分片实际章节，并记录 `split` 信息）；`_document-map.md` 保留全文目录并加注拆分说明，实际文件以本文件为准
- 全局索引：`ufs-support-expert/specs/_index.md`

## 包含章节（38 个）

| # | 章节 | 标题 | 文件 | PDF页 | 图表数 |
|---|---|---|---|---|---|
| 1 | 8.14.4 | 8.14.4 Traffic Analyzer (TstDst) | `ch-8.14.4-traffic-analyzer-tstdst.md` | 275-280 | 1 |
| 2 | 8.15 | 8.15 Transport Layer and Network Layer Interaction | `ch-8.15-transport-layer-and-network-layer-interaction.md` | 280-281 | 1 |
| 3 | 8.16 | 8.16 Management Information Base and Protocol Constants | `ch-8.16-management-information-base-and-protocol-constants.md` | 281-285 | 0 |
| 4 | 9 | 9 Device Management Entity (DME) | `ch-9-device-management-entity-dme.md` | 285-286 | 1 |
| 5 | 9.1-9.2 | 9.1 DME Control ... 9.2 DME Configuration | `ch-9.1-9.2-dme-control.md` | 286-286 | 0 |
| 6 | 9.2.1-9.2.2 | 9.2.1 Attributes ... 9.2.2 Attribute Routing | `ch-9.2.1-9.2.2-attributes.md` | 286-287 | 1 |
| 7 | 9.3 | 9.3 DME Service Functionality and Features | `ch-9.3-dme-service-functionality-and-features.md` | 287-287 | 0 |
| 8 | 9.3.1-9.3.3 | 9.3.1 UniPro Cold Reset ... 9.3.3 EndPointReset | `ch-9.3.1-9.3.3-unipro-cold-reset.md` | 287-288 | 0 |
| 9 | 9.4-9.5 | 9.4 Initializing UniPro Attributes after Reset ... 9.5 Hibernate | `ch-9.4-9.5-initializing-unipro-attributes-after-reset.md` | 288-289 | 1 |
| 10 | 9.5.1-9.5.2 | 9.5.1 Entering Hibernate ... 9.5.2 Exiting Hibernate (Un-hibernate) | `ch-9.5.1-9.5.2-entering-hibernate.md` | 289-292 | 4 |
| 11 | 9.5.3 | 9.5.3 Failing to Enter or Exit Hibernate | `ch-9.5.3-failing-to-enter-or-exit-hibernate.md` | 292-293 | 0 |
| 12 | 9.6 | 9.6 DME Power Mode Change | `ch-9.6-dme-power-mode-change.md` | 293-293 | 1 |
| 13 | 9.6.1-9.6.3 | 9.6.1 Issuing the Request ... 9.6.3 Completion | `ch-9.6.1-9.6.3-issuing-the-request.md` | 293-294 | 0 |
| 14 | 9.7-9.8 | 9.7 Features Assumed From Other Layers ... 9.8 DME_SAP | `ch-9.7-9.8-features-assumed-from-other-layers.md` | 294-295 | 0 |
| 15 | 9.8.1 | 9.8.1 Configuration Primitives | `ch-9.8.1-configuration-primitives.md` | 295-301 | 0 |
| 16 | 9.8.2 | 9.8.2 Control Primitives | `ch-9.8.2-control-primitives.md` | 301-314 | 0 |
| 17 | 9.9-9.10 | 9.9 UniPro Versioning ... 9.10 UniPro States | `ch-9.9-9.10-unipro-versioning.md` | 314-317 | 1 |
| 18 | 9.11 | 9.11 Reset and Boot Procedures | `ch-9.11-reset-and-boot-procedures.md` | 317-317 | 0 |
| 19 | 9.11.1-9.11.3 | 9.11.1 Reset Procedure ... 9.11.3 Boot Procedure Example (informative) | `ch-9.11.1-9.11.3-reset-procedure.md` | 317-321 | 3 |
| 20 | 9.12-9.13 | 9.12 DME DDB L1 ... 9.13 Quality of Service Monitoring | `ch-9.12-9.13-dme-ddb-l1.md` | 321-322 | 0 |
| 21 | 9.13.1-9.13.3 | 9.13.1 PA_INIT Monitoring ... 9.13.3 Outbound Link Monitoring | `ch-9.13.1-9.13.3-pa-init-monitoring.md` | 322-324 | 1 |
| 22 | 9.14 | 9.14 DME Attributes for QoS Measurement | `ch-9.14-dme-attributes-for-qos-measurement.md` | 324-327 | 0 |
| 23 | Annex A | Annex A Lane Management and Link Errors | `ch-Annex A-annex-a-lane-management-and-link-errors.md` | 327-328 | 1 |
| 24 | A.1 | A.1 PowerMode Change | `ch-A.1-powermode-change.md` | 328-335 | 8 |
| 25 | A.2 | A.2 Hibernate | `ch-A.2-hibernate.md` | 335-337 | 2 |
| 26 | Annex B | Annex B Data Link Layer (informative) | `ch-Annex B-annex-b-data-link-layer-informative.md` | 337-337 | 1 |
| 27 | B.1 | B.1 Reliability Scenarios | `ch-B.1-reliability-scenarios.md` | 337-337 | 1 |
| 28 | B.1.1 | B.1.1 Timeout Mechanism | `ch-B.1.1-timeout-mechanism.md` | 337-340 | 3 |
| 29 | B.1.2 | B.1.2 Retransmission Mechanism | `ch-B.1.2-retransmission-mechanism.md` | 340-349 | 8 |
| 30 | B.2 | B.2 Preemption Scenarios | `ch-B.2-preemption-scenarios.md` | 349-349 | 3 |
| 31 | B.2.1 | B.2.1 Forward Link | `ch-B.2.1-forward-link.md` | 349-350 | 5 |
| 32 | B.2.2 | B.2.2 Reverse Link | `ch-B.2.2-reverse-link.md` | 350-354 | 8 |
| 33 | B.3 | B.3 CCITT CRC-16 Example | `ch-B.3-ccitt-crc-16-example.md` | 354-355 | 1 |
| 34 | Annex C | Annex C SAP Primitive Formalism (informative) | `ch-Annex C-annex-c-sap-primitive-formalism-informative.md` | 355-356 | 2 |
| 35 | C.1 | C.1 Additional SAP Primitives | `ch-C.1-additional-sap-primitives.md` | 356-359 | 2 |
| 36 | Annex D | Annex D CPort Signal Interface (informative) | `ch-Annex D-annex-d-cport-signal-interface-informative.md` | 359-360 | 1 |
| 37 | D.1 | D.1 Multiplexed CPort Signal Interface | `ch-D.1-multiplexed-cport-signal-interface.md` | 360-361 | 2 |
| 38 | D.1.1 | D.1.1 Signal Definition | `ch-D.1.1-signal-definition.md` | 361-368 | 2 |

## 同规范其他分片

| Skill | 分片 | 覆盖章节 | 章节数 |
|---|---|---|---|
| `ufs-spec-unipro-v18-p1` | 1/3 | 1 – 8.14.3 | 105 |
| `ufs-spec-unipro-v18-p3` | 3/3 | D.1.2 – Annex F-G | 20 |

## 本分片图片原件

- `fig-100.png`
- `fig-101.png`
- `fig-102.png`
- `fig-103.png`
- `fig-104.png`
- `fig-105.png`
- `fig-106.png`
- `fig-107.png`
- `fig-108.png`
- `fig-109.png`
- `fig-110.png`
- `fig-111.png`
- `fig-112.png`
- `fig-113.png`
- `fig-114.png`
- `fig-115.png`
- `fig-116.png`
- `fig-117.png`
- `fig-118.png`
- `fig-119.png`
- `fig-120.png`
- `fig-121.png`
- `fig-122.png`
- `fig-123.png`
- `fig-124.png`
- `fig-125.png`
- `fig-126.png`
- `fig-127.png`
- `fig-128.png`
- `fig-129.png`
- `fig-130.png`
- `fig-131.png`
- `fig-132.png`
- `fig-133.png`
- `fig-134.png`
- `fig-135.png`
- `fig-136.png`
- `fig-137.png`
- `fig-138.png`
- `fig-139.png`
- `fig-140.png`
- `fig-141.png`
- `fig-142.png`
- `fig-143.png`
- `fig-144.png`
- `fig-95.png`
- `fig-96.png`
- `fig-97.png`
- `fig-98.png`
- `fig-99.png`
