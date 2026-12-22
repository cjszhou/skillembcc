# 分片信息：JESD223F / ufs-spec-jesd223f

- 规范短名：`JESD223F`
- 规范版本：UFSHCI 4.1
- 适配 UFS 版本：UFS 4.1
- 分片：1/1
- 语料目录：`specs/jesd223f/`（相对本 Skill 目录）
- 本分片章节数：63；图片数：31；图表描述数：31
- 元数据与目录：`_meta.yaml` 已按本分片裁剪（`chapters_converted` 只列本分片实际章节，并记录 `split` 信息）；`_document-map.md` 保留全文目录并加注拆分说明，实际文件以本文件为准
- 全局索引：`ufs-support-expert/specs/_index.md`

## 包含章节（63 个）

| # | 章节 | 标题 | 文件 | PDF页 | 图表数 |
|---|---|---|---|---|---|
| 1 | 1-3 | 1 Scope ... 3  Acronyms, Terms and Definitions, Keywords, and Conventions | `ch-1-3-scope.md` | 11-12 | 0 |
| 2 | 3.1-3.3 | 3.1 Acronyms ... 3.3 Keywords | `ch-3.1-3.3-acronyms.md` | 12-15 | 0 |
| 3 | 4 | 4  Architectural Overview | `ch-4-architectural-overview.md` | 15-15 | 1 |
| 4 | 4.1-4.3 | 4.1 Outside of Scope ... 4.3  Transfer Request Interface | `ch-4.1-4.3-outside-of-scope.md` | 15-19 | 2 |
| 5 | 4.4 | 4.4 Multi-Circular Queue for UFSHCI4.0 | `ch-4.4-multi-circular-queue-for-ufshci4-0.md` | 19-20 | 1 |
| 6 | 4.4.1-4.4.6 | 4.4.1 Multi-Circular Queue (MCQ) Definition ... 4.4.6 (Informative) Processing Abort in MCQ Mode: An Implementation Example | `ch-4.4.1-4.4.6-multi-circular-queue-mcq-definition.md` | 20-26 | 4 |
| 7 | 4.4.7 | 4.4.7 (Informative) Task Management in MCQ Mode | `ch-4.4.7-informative-task-management-in-mcq-mode.md` | 26-28 | 0 |
| 8 | 5 | 5 UFS Host Controller Register Interface | `ch-5-ufs-host-controller-register-interface.md` | 28-28 | 0 |
| 9 | 5.1 | 5.1 Register Map | `ch-5.1-register-map.md` | 28-31 | 0 |
| 10 | 5.2 | 5.2 Host Controller Capabilities Registers | `ch-5.2-host-controller-capabilities-registers.md` | 31-31 | 0 |
| 11 | 5.2.1-5.2.5 | 5.2.1 Offset 00h: CAP – Controller Capabilities ... 5.2.5 Offset 10h: HCPID – Host Controller Identification Descriptor – Product ID | `ch-5.2.1-5.2.5-offset-00h-cap-controller-capabilities.md` | 31-36 | 0 |
| 12 | 5.2.6-5.2.7 | 5.2.6 Offset 14h: HCMID – Host Controller Identification Descriptor – Manufacturer ID ... 5.2.7 Offset 18h: AHIT – Auto-Hibernate Idle Timer | `ch-5.2.6-5.2.7-offset-14h-hcmid-host-controller-identification-descriptor-manufacturer-id.md` | 36-38 | 0 |
| 13 | 5.3 | 5.3 Operation and Runtime Registers | `ch-5.3-operation-and-runtime-registers.md` | 38-38 | 0 |
| 14 | 5.3.1-5.3.2 | 5.3.1 Offset 20h: IS – Interrupt Status ... 5.3.2 Offset 24h: IE – Interrupt Enable | `ch-5.3.1-5.3.2-offset-20h-is-interrupt-status.md` | 38-42 | 0 |
| 15 | 5.3.3-5.3.5 | 5.3.3 Offset 2Ch: HCSEXT – Host Controller Status Extended ... 5.3.5 Offset 34h: HCE – Host Controller Enable | `ch-5.3.3-5.3.5-offset-2ch-hcsext-host-controller-status-extended.md` | 42-45 | 0 |
| 16 | 5.3.6-5.3.7 | 5.3.6 Offset 38h: UECPA – Host UIC Error Code PHY Adapter Layer ... 5.3.7 Offset 3Ch: UECDL – Host UIC Error Code Data Link Layer | `ch-5.3.6-5.3.7-offset-38h-uecpa-host-uic-error-code-phy-adapter-layer.md` | 45-46 | 0 |
| 17 | 5.3.8-5.3.9 | 5.3.8 Offset 40h: UECN – Host UIC Error Code Network Layer ... 5.3.9 Offset 44h: UECT – Host UIC Error Code Transport Layer | `ch-5.3.8-5.3.9-offset-40h-uecn-host-uic-error-code-network-layer.md` | 46-47 | 0 |
| 18 | 5.3.10-5.3.11 | 5.3.10 Offset 48h: UECDME – Host UIC Error Code ... 5.3.11 Offset 4Ch: UTRIACR – UTP Transfer Request Interrupt Aggregation Control Register | `ch-5.3.10-5.3.11-offset-48h-uecdme-host-uic-error-code.md` | 47-49 | 0 |
| 19 | 5.4.1-5.4.6 | 5.4.1 Offset 50h: UTRLBA – UTP Transfer Request List Base Address ... 5.4.6 Offset 64h: UTRLCNR – UTP Transfer Request List Completion Notification Register | `ch-5.4.1-5.4.6-offset-50h-utrlba-utp-transfer-request-list-base-address.md` | 49-52 | 0 |
| 20 | 5.5.1-5.5.5 | 5.5.1 Offset 70h: UTMRLBA – UTP Task Management Request List Base Address ... 5.5.5 Offset 80h: UTMRLRSR – UTP Task Management Request List Run Stop Register | `ch-5.5.1-5.5.5-offset-70h-utmrlba-utp-task-management-request-list-base-address.md` | 52-54 | 0 |
| 21 | 5.6.1-5.6.2 | 5.6.1 Offset 90h: UICCMD – UIC Command ... 5.6.2 Offset 94h: UICCMDARG1 – UIC Command Argument 1 | `ch-5.6.1-5.6.2-offset-90h-uiccmd-uic-command.md` | 54-56 | 0 |
| 22 | 5.6.3-5.6.4 | 5.6.3 Offset 98h: UICCMDARG2 – UIC Command Argument 2 ... 5.6.4 Offset 9Ch: UICCMDARG3 – UIC Command Argument 3 | `ch-5.6.3-5.6.4-offset-98h-uiccmdarg2-uic-command-argument-2.md` | 56-57 | 0 |
| 23 | 5.6.5 | 5.6.5 Attributes for Local L2 Timers | `ch-5.6.5-attributes-for-local-l2-timers.md` | 57-58 | 0 |
| 24 | 5.7.1 | 5.7.1 Offset C0h to FFh: VS – Vendor Specific | `ch-5.7.1-offset-c0h-to-ffh-vs-vendor-specific.md` | 58-58 | 0 |
| 25 | 5.8.1-5.8.3 | 5.8.1 Offset 100h: CCAP – Crypto Capability ... 5.8.3 x-CRYPTOCFG – Crypto Configuration X | `ch-5.8.1-5.8.3-offset-100h-ccap-crypto-capability.md` | 58-62 | 1 |
| 26 | 5.9.1-5.9.3 | 5.9.1 Offset 300h – Global Config Register ... 5.9.3 Interrupt Topology | `ch-5.9.1-5.9.3-offset-300h-global-config-register.md` | 62-64 | 0 |
| 27 | 5.9.4 | 5.9.4 Submission Queues (SQ) Configuration Registers | `ch-5.9.4-submission-queues-sq-configuration-registers.md` | 64-68 | 0 |
| 28 | 5.9.5 | 5.9.5 Completion Queues (CQ) Configuration Registers | `ch-5.9.5-completion-queues-cq-configuration-registers.md` | 68-71 | 0 |
| 29 | 5.9.6 | 5.9.6 Operation and Runtime Registers - Submission Queues and Completion Queues | `ch-5.9.6-operation-and-runtime-registers-submission-queues-and-completion-queues.md` | 71-79 | 0 |
| 30 | 6 | 6 Data Structures | `ch-6-data-structures.md` | 79-79 | 0 |
| 31 | 6.1 | 6.1 Legacy Single Doorbell Mode - UTP Transfer Request List | `ch-6.1-legacy-single-doorbell-mode-utp-transfer-request-list.md` | 79-79 | 0 |
| 32 | 6.1.1 | 6.1.1 UTP Transfer Request Descriptor | `ch-6.1.1-utp-transfer-request-descriptor.md` | 79-84 | 1 |
| 33 | 6.1.2 | 6.1.2 UTP Command Descriptor | `ch-6.1.2-utp-command-descriptor.md` | 84-87 | 3 |
| 34 | 6.2 | 6.2   Multi Queue (MCQ) Mode – Submission Queue (SQ) & Completion Queue (CQ) | `ch-6.2-multi-queue-mcq-mode-submission-queue-sq-completion-queue-cq.md` | 87-87 | 0 |
| 35 | 6.2.1 | 6.2.1 Submission Queue (SQ) | `ch-6.2.1-submission-queue-sq.md` | 87-87 | 0 |
| 36 | 6.2.2 | 6.2.2 Completion Queue (CQ) | `ch-6.2.2-completion-queue-cq.md` | 87-89 | 1 |
| 37 | 6.3 | 6.3 UTP Task Management Request List | `ch-6.3-utp-task-management-request-list.md` | 89-89 | 0 |
| 38 | 6.3.1 | 6.3.1 UTP Task Management Request Descriptor | `ch-6.3.1-utp-task-management-request-descriptor.md` | 89-91 | 1 |
| 39 | 6.4 | 6.4 Key Organization for Cryptographic Algorithms | `ch-6.4-key-organization-for-cryptographic-algorithms.md` | 91-91 | 0 |
| 40 | 6.4.1 | 6.4.1 AES-XTS | `ch-6.4.1-aes-xts.md` | 91-93 | 3 |
| 41 | 6.4.2-6.4.3 | 6.4.2 Microsoft BitlockerTM AES-CBC ... 6.4.3 AES-ECB | `ch-6.4.2-6.4.3-microsoft-bitlockertm-aes-cbc.md` | 93-95 | 4 |
| 42 | 6.4.4 | 6.4.4 ESSIV-AES-CBC | `ch-6.4.4-essiv-aes-cbc.md` | 95-95 | 0 |
| 43 | 7 | 7 Theory of Operation | `ch-7-theory-of-operation.md` | 95-96 | 0 |
| 44 | 7.1.1-7.1.3 | 7.1.1 Host Controller Initialization ... 7.1.3 CRYPTOCFG Configuration Procedure | `ch-7.1.1-7.1.3-host-controller-initialization.md` | 96-99 | 1 |
| 45 | 7.2 | 7.2 Data Transfer Operation | `ch-7.2-data-transfer-operation.md` | 99-99 | 0 |
| 46 | 7.2.1 | 7.2.1 Basic Steps when Building a UTP Transfer Request | `ch-7.2.1-basic-steps-when-building-a-utp-transfer-request.md` | 99-100 | 0 |
| 47 | 7.2.2 | 7.2.2 UPIU Processing | `ch-7.2.2-upiu-processing.md` | 100-103 | 0 |
| 48 | 7.2.3 | 7.2.3 Processing UTP Transfer Request Completion | `ch-7.2.3-processing-utp-transfer-request-completion.md` | 103-105 | 0 |
| 49 | 7.3 | 7.3 Task Management Function | `ch-7.3-task-management-function.md` | 105-105 | 0 |
| 50 | 7.3.1-7.3.2 | 7.3.1 Basic Steps When Building a UTP Task Management Request ... 7.3.2 Processing UTP Task Management Completion | `ch-7.3.1-7.3.2-basic-steps-when-building-a-utp-task-management-request.md` | 105-106 | 0 |
| 51 | 7.4 | 7.4 UIC Power Mode Change | `ch-7.4-uic-power-mode-change.md` | 106-107 | 1 |
| 52 | 7.4.1 | 7.4.1 Adapt | `ch-7.4.1-adapt.md` | 107-108 | 0 |
| 53 | 7.5.1-7.5.3 | 7.5.1 Command Processing Order ... 7.5.3 Data Unit Processing Order for Cryptographic Operations | `ch-7.5.1-7.5.3-command-processing-order.md` | 108-110 | 2 |
| 54 | 8 | 8 Error Reporting and Handling | `ch-8-error-reporting-and-handling.md` | 110-110 | 0 |
| 55 | 8.1.1-8.1.7 | 8.1.1 System Bus Error ... 8.1.7 Hibernate Enter/Exit Error | `ch-8.1.1-8.1.7-system-bus-error.md` | 110-112 | 0 |
| 56 | 8.2.1-8.2.7 | 8.2.1 System Bus Error Handling ... 8.2.7 Hibernate Enter/Exit Error Handling | `ch-8.2.1-8.2.7-system-bus-error-handling.md` | 112-115 | 0 |
| 57 | 9 | 9 (Informative) Encryption Engine Details | `ch-9-informative-encryption-engine-details.md` | 115-115 | 0 |
| 58 | 9.1.1-9.1.3 | 9.1.1 Overview ... 9.1.3 Tweak | `ch-9.1.1-9.1.3-overview.md` | 115-116 | 1 |
| 59 | 9.2.1-9.2.6 | 9.2.1 Background ... 9.2.6 Encryption / Decryption | `ch-9.2.1-9.2.6-background.md` | 116-118 | 2 |
| 60 | 9.3.1 | 9.3.1 Overview | `ch-9.3.1-overview.md` | 118-119 | 1 |
| 61 | 9.4.1-9.4.4 | 9.4.1 Background ... 9.4.4 Initialization Vector (IV) | `ch-9.4.1-9.4.4-background.md` | 119-119 | 0 |
| 62 | 9.4.5 | 9.4.5 Encryption / Decryption | `ch-9.4.5-encryption-decryption.md` | 119-120 | 1 |
| 63 | Annex A | Annex A  (Informative) Differences between Revisions | `ch-Annex A-annex-a-informative-differences-between-revisions.md` | 120-124 | 0 |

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
- `fig-4.png`
- `fig-5.png`
- `fig-6.png`
- `fig-7.png`
- `fig-8.png`
- `fig-9.png`
