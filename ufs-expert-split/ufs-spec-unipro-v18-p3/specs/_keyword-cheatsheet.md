# 高频检索关键词速查表

> 按主题整理的常用英文检索关键词，用于 `Grep` 在规范语料目录中定位内容。

---

## JESD220G（UFS器件协议）

### UPIU相关
- `UPIU`, `UFS Protocol Information Unit`
- `Transaction Type`, `COMMAND UPIU`, `RESPONSE UPIU`, `DATA IN UPIU`, `DATA OUT UPIU`
- `RTT UPIU`, `READY TO TRANSFER`
- `TASK MANAGEMENT REQUEST`, `TASK MANAGEMENT RESPONSE`
- `QUERY REQUEST`, `QUERY RESPONSE`
- `REJECT UPIU`, `NOP OUT`, `NOP IN`
- `Task Tag`, `Flags`, `Initiator ID`, `Target ID`, `LUN`
- `Response Status`, `OCS`, `Overall Command Status`
- `Data Segment Length`, `EHS Length`

### SCSI命令
- `SCSI Command`, `CDB`, `Command Descriptor Block`
- `READ(6)`, `READ(10)`, `READ(16)`
- `WRITE(6)`, `WRITE(10)`, `WRITE(16)`
- `INQUIRY`, `READ CAPACITY(10)`, `READ CAPACITY(16)`
- `REQUEST SENSE`, `Sense Key`, `ASC`, `ASCQ`
- `START STOP UNIT`, `TEST UNIT READY`
- `REPORT LUNS`, `FORMAT UNIT`, `UNMAP`
- `SECURITY PROTOCOL IN`, `SECURITY PROTOCOL OUT`
- `SYNCHRONIZE CACHE`, `SEND DIAGNOSTIC`
- `BARRIER` (UFS 4.1)
- `Task Management`, `ABORT TASK`, `LOGICAL UNIT RESET`, `TARGET RESET`

### Descriptor/Attribute/Flag
- `Descriptor`, `Attribute`, `Flag`, `IDN`, `Identification Number`
- `Device Descriptor`, `Configuration Descriptor`, `Unit Descriptor`
- `Geometry Descriptor`, `Health Descriptor`, `RPMB Descriptor`, `WriteBooster Descriptor`
- `String Descriptor`, `Interconnect Descriptor`
- `bLength`, `bDescriptorIDN`, `bDeviceType`, `wManufacturerID`
- `bBootLunEn`, `bCurrentPowerMode`, `fWriteBoosterEn`
- `bDeviceLifeTimeEst`, `bPreEOLInfo`, `wManufacturerID`, `bProductIndex`
- `Query Function`, `Standard Query`, `Read Descriptor`, `Write Descriptor`
- `Read Attribute`, `Write Attribute`, `Read Flag`, `Set Flag`, `Clear Flag`, `Toggle Flag`

### 电源管理
- `Power Mode`, `Power Management`, `Active`, `Idle`, `Sleep`, `DeepSleep`, `PowerDown`
- `Power Mode Transition`, `START STOP UNIT Power Condition`
- `Hibernate`, `Hibernate Enter`, `Hibernate Exit`
- `Auto Hibernate`, `AHIT`, `Auto-Hibernate Idle Timer`

### 功能特性
- `RPMB`, `Replay Protected Memory Block`
- `Authenticated Data Write`, `Authenticated Data Read`, `RPMB Key Program`
- `Write Counter`, `MAC`, `HMAC-SHA256`, `Nonce`, `RPMB Purge`
- `WriteBooster`, `WriteBooster Buffer`, `WriteBooster Flush`
- `HPB`, `Host Performance Booster`
- `Boot`, `Boot LU`, `Well Known LU`, `Boot Operation`
- `Secure Removal`, `Write Protect`, `Permanent Write Protect`, `Power On Write Protect`
- `OOO`, `Out of Order`, `BARRIER`, `HID`, `Host Initiated Defragmentation`
- `Fast Recovery`, `Advanced RPMB`, `Field Firmware Update`
- `Device Health`, `Thermal Management`, `Life Span Estimation`

### 枚举与初始化
- `Enumeration`, `fDeviceInit`, `Device Initialization`
- `UIC Layer`, `UTP Layer`

---

## JESD223F（主机控制器接口）

### 寄存器
- `Register Map`, `Register Offset`
- `CAP`, `Controller Capabilities`, `MCQCAP`, `VER`, `Version`
- `EXT_CAP`, `HCPID`, `HCMID`, `AHIT`
- `IS`, `Interrupt Status`, `IE`, `Interrupt Enable`
- `HCS`, `Host Controller Status`, `HCSEXT`, `HCE`, `Host Controller Enable`
- `UECPA`, `UECDL`, `UECN`, `UECT`, `UECDME` (UIC Error Code)
- `UTRIACR`, `Interrupt Aggregation Control`
- `UTRLBA`, `UTRLBAU`, `UTRLDBR`, `UTRLCLR`, `UTRLRSR`, `UTRLCNR`
- `UTMRLBA`, `UTMRLBAU`, `UTMRLDBR`, `UTMRLCLR`, `UTMRLRSR`
- `UICCMD`, `UIC Command`, `UICCMDARG1`, `UICCMDARG2`, `UICCMDARG3`
- `CCAP`, `Crypto Capability`, `CRYPTOCFG`, `Crypto Configuration`
- `MCQConfig`, `SQATTR`, `SQLBA`, `SQUBA`, `SQDAO`, `SQISAO`, `SQCFG`
- `CQATTR`, `CQLBA`, `CQUBA`, `CQDAO`, `CQISAO`, `CQCFG`
- `SQHP`, `SQTP`, `SQRTC`, `SQCTI`, `SQRTS`, `SQIS`, `SQIE`
- `CQHP`, `CQTP`, `CQIS`, `CQIE`, `MCQIACR`
- `VS`, `Vendor Specific Registers`

### 数据结构
- `UTRD`, `UTP Transfer Request Descriptor`
- `UTMRD`, `UTP Task Management Request Descriptor`
- `PRDT`, `Physical Region Description Table`
- `CDB`, `Command Descriptor Block`
- `OCS`, `Overall Command Status`, `UTP Command Descriptor`
- `SQ Entry`, `CQ Entry`, `Submission Queue`, `Completion Queue`
- `MCQ`, `Multi-Circular Queue`

### 操作流程
- `Host Controller Initialization`, `HCE Enable`
- `Data Transfer Operation`, `Build UTP Transfer Request`
- `UPIU Processing`, `Outbound UPIU`, `Inbound UPIU`
- `Processing Completion`, `Doorbell`, `Ring Doorbell`
- `Task Management Function`, `Build UTP Task Management Request`
- `UIC Power Mode Change`, `Adapt`, `ADAPT Equalization`
- `Crypto Configuration`, `CRYPTOCFG Procedure`

### 错误处理
- `Error Types`, `System Bus Error`, `UIC Error`, `UIC Command Error`
- `UTP Error`, `Host Controller Fatal Error`, `Device Error`
- `Hibernate Enter Error`, `Hibernate Exit Error`
- `Error Handling`, `Command Processing Order`, `RTT Processing Rules`

---

## MIPI UniPro v1.8（链路层）

### 分层
- `L1.5`, `PHY Adapter Layer`, `PA Layer`
- `L2`, `Data Link Layer`, `DL Layer`
- `L3`, `Network Layer`, `N Layer`
- `L4`, `Transport Layer`, `T Layer`, `CPort`
- `DME`, `Device Management Entity`
- `SAP`, `Service Access Point`, `Service Primitive`
- `PDU`, `Protocol Data Unit`, `PA_PDU`, `DL_Frame`, `N_Packet`, `T_Segment`

### 管理原语
- `DME_GET`, `DME_SET`, `DME_PEER_GET`, `DME_PEER_SET`
- `DME_POWERON`, `DME_POWEROFF`, `DME_ENABLE`, `DME_RESET`
- `DME_ENDPOINTRESET`, `DME_LINKSTARTUP`, `DME_LINKLOST`
- `DME_HIBERNATE_ENTER`, `DME_HIBERNATE_EXIT`, `DME_POWERMODE`
- `DME_TEST_MODE`, `DME_ERROR`, `DME_QoS`
- `PA_LM_`, `DL_LM_`, `N_LM_`, `T_LM_` (Layer Management)
- `PA_INIT`, `PA_LANE_ALIGN`, `PA_DATA`

### 属性（MIB）
- `PA_`, `DL_`, `N_`, `T_` 属性前缀
- `PA_PWRMode`, `PA_ActiveTxDataLanes`, `PA_ActiveRxDataLanes`
- `PA_TxGear`, `PA_RxGear`, `PA_TxPWRMode`, `PA_RxPWRMode`
- `PA_AvailTxDataLanes`, `PA_AvailRxDataLanes`
- `DL_FC0ProtectionTimeOutVal`, `DL_Tc0ReplayTimeOutVal`

### 链路流程
- `Link Startup`, `Link Startup Sequence`, `Phases of Link Startup`
- `Initialization Phase`, `Data Lane Discovery`, `Data Lane Realignment`
- `Capability Exchange`, `PACP_CAP_ind`
- `Power Mode Change`, `PACP_PWR_req`, `PACP_PWR_cnf`
- `Fast_Mode`, `Slow_Mode`, `Hibernate_Mode`, `Off_Mode`
- `Hibernate`, `Enter Hibernate`, `Exit Hibernate`, `Pre-Hibernate Exit`
- `Reset`, `Cold Reset`, `Warm Reset`, `EndPointReset`
- `Lane Configuration`, `Lane Synchronization`

### 数据链路层
- `AFC`, `Acknowledgment and Flow Control Frame`
- `NAC`, `Negative Acknowledgment Control Frame`
- `Replay`, `Retransmission`, `Sequence Number`
- `Flow Control`, `TC0`, `TC1`, `Traffic Class`, `Frame Preemption`
- `AFCx Frame Transmission`, `NAC Frame Transmission`
- `Error Detection`, `CRC`, `CCITT CRC-16`

### 传输层
- `CPort`, `CPortID`, `Connection`, `TC0/TC1`
- `Segmentation`, `Reassembly`, `EOM`, `End of Message`
- `FCT`, `Flow Control Token`, `End-to-End Flow Control`
- `CSD`, `CSV`, `CPort Safety Valve`
- `T_CO_DATA`, `T_CO_FLOWCONTROL`

### PHY Adapter
- `PACP`, `PA Control Protocol`
- `PACP_CAP_ind`, `PACP_CAP_EXT1_ind`, `PACP_CAP_EXT2_ind`
- `PACP_EPR_ind`, `PACP_TEST_MODE_req`
- `PACP_GET_req`, `PACP_SET_req`
- `PA Hibernate`, `Power State Mapping`
- `PHY Testing`, `CJTPAT`, `CRPAT`
- `M-PHY Data Scrambling`, `Skip Symbol Insertion`
- `Burst Start`, `Deskew Pattern`, `Dummy Burst`, `Burst End`

---

## MIPI M-PHY v5.0（物理层）

### 基础概念
- `PIN`, `LINE`, `LANE`, `SUB-LINK`, `LINK`, `M-PORT`
- `MODULE`, `Type-I MODULE`, `Type-II MODULE`

### LINE状态机
- `LINE State`, `SAVE State`, `BURST State`, `BREAK State`
- `STALL`, `SLEEP`, `HIBERN8`, `DISABLED`, `UNPOWERED`
- `Power-Up Cycle`, `SAVE States`
- `PREPARE for BURST`, `SYNC`, `ADAPT`, `PAYLOAD`, `Closure of BURST`
- `HS-BURST`, `PWM-BURST`, `SYS-BURST`
- `LINE-RESET`, `LINE-CFG`, `LINE-INIT`
- `LCC`, `Line Control Command`, `LCC-WRITE`, `LCC-READ`
- `RCT`, `Re-Configuration Trigger`

### 速率与Gear
- `HS-GEAR`, `HS-G1`, `HS-G2`, `HS-G3`, `HS-G4`, `HS-G5`
- `PWM-GEAR`, `PWM-G0`~`PWM-G7`
- `Rate A`, `Rate B`, `Data Rate`
- `BURST MODE`, `GEAR`

### 编码与符号
- `8b10b`, `Line Coding`, `Data Symbols`, `Control Symbols`
- `Running Disparity`, `RD`, `M-TX Coding Rules`, `M-RX Disparity Handling`
- `Bit Order`, `Binary Value`
- `SYNC Pattern`, `DIF-N`, `DIF-Z`
- `M-TX-DATA`, `M-RX-DATA`, `M-LANE-SYMBOL`

### 状态机
- `State Machine`, `FSM`, `Finite State Machine`
- `M-TX`, `M-RX`, `M-CTRL`
- `M-LANE-PREPARE`, `M-LANE-SYNC`, `M-LANE-BurstEnd`
- `M-LANE-HIBERN8Exit`, `M-LANE-SaveState`
- `M-LANE-AdaptStart`, `M-LANE-AdaptComplete`
- `M-CTRL-CFGGET`, `M-CTRL-CFGSET`, `M-CTRL-CFGREADY`
- `M-CTRL-RESET`, `M-CTRL-LINERESET`

### 信号与电气
- `Differential Signal`, `Common-mode Voltage`
- `Termination Resistance`, `Return Loss`
- `HS-TX Characteristics`, `Rise Time`, `Fall Time`, `Slew Rate`
- `Intra-LANE Skew`, `LANE-to-LANE Skew`, `Jitter`, `Eye Opening`
- `De-emphasis`, `Transmit Equalization`, `RX Equalization`
- `ADAPT`, `Adaptation`, `Equalizer`, `ADAPT Sequence`
- `HS-RX Characteristics`, `PWM-TX`, `PWM-RX`
- `SQ-RX`, `Squelch`, `Squelch Voltage`

### 配置与属性
- `Configuration Process`, `Configuration Parameters`
- `M-TX Attributes`, `M-RX Attributes`
- `TX_LCC_Enable`, `TX_PWM_BURST_Closure_Extension`
- `Polarity Control`, `Multi-LANE`
- `OMC`, `Optical Media Converter`
- `Test Mode`, `LOOPBACK Mode`, `Test Pattern`

---

## 跨层通用关键词

- `Initialization`, `Enumeration`
- `Reset`, `Hardware Reset`, `Software Reset`
- `Error Handling`, `Error Recovery`
- `Timeout`, `Retry`
- `Interrupt`, `Interrupt Handler`
- `DMA`, `Physical Address`, `Cache Coherency`
- `Endian`, `Big Endian`, `Little Endian`, `Byte Swap`
- `UFS Version`, `UFS 3.1`, `UFS 4.0`, `UFS 4.1`
- `Version Differences`, `Annex E`
