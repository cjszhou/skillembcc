---
spec: JESD220G
spec_version: "UFS 4.1"
section: "4.1-4.3"
title: "4.1 General Features ... 4.3 Functional Features"
parent_sections: ["4 Introduction"]
pdf_pages: "27-29"
printed_pages: "7-9"
has_tables: false
figures: []
---

# 4.1 General Features

- 
Target performance o High speed GEARs (1)
- 
Support for GEAR1 is mandatory
- 
Support for GEAR2 is mandatory
- 
Support for GEAR3 is mandatory
- 
Support for GEAR4 is mandatory
- 
Support for GEAR5 is mandatory
- 
Target host applications o Mobile phone, UMPC, DSC, PMP, MP3 and any other applications that require mass storage, bootable mass storage, and external card
- 
Target device types o External card o Embedded device
- 
Mass storage and bootable mass storage o Future expansion of device class types
- 
I/O devices, camera, wireless, … , etc.
- 
Topology o One device per UFS port.
- 
UFS Layering o UFS Command Set Layer (UCS)
- 
Simplified SCSI command set based on SBC and SPC. UFS will not modify these SBC and SPC Compliant commands. Option for defining UFS Native command and future extension exist. o UFS Transport Protocol Layer (UTP)
- 
JEDEC to define the supported protocol layer, i.e., UTP for SCSI. This does not exclude the support of other protocol in UFS Transport Protocol Layer. o UFS Interconnect Layer (UIC)
- 
MIPI UniPro® [MIPI-UniPro] is adopted for data link layer
- 
MIPI M-PHY® [MIPI-M-PHY ] is adopted for physical layer NOTE 1 See 6.4.1 for details.

### 4.2 Interface Features

- 
Three power supplies o VCCQ power supply: 1.2 V (nominal) o VCCQ2 power supply: 1.8 V (nominal) o VCC power supply: 2.5 V (nominal)
- 
Signaling as defined by [MIPI-M-PHY] o 400 or 620 mVp (not terminated) o 200 or 310 mVp (terminated)
- 
8b10b line coding, as defined by MIPI M-PHY
- 
High reliability – BER under 10-12
- 
Two signaling schemes o Low-speed mode with PWM signaling scheme o High-Speed burst mode
- 
Multiple gears defined for High-Speed mode
- 
Only Gear 1 supported in Low Speed mode
- 
Adapt (M-PHY® versions 4.1 and above) o M-RX equalizer training to adapt to the channel characteristic

### 4.3 Functional Features

UFS functional features are NAND management features. These include
- 
Similar functional features as eMMC
- 
Boot Operation Mode
- 
Multiple logical units with configurable characteristics
- 
Replay Protected Memory Block (RPMB)
- 
Reliable write operation
- 
Background operations
- 
Secure operations, Purge and Erase to enhance data security
- 
Write Protection options, including Permanent and Power-On Write Protection
- 
Signed access to a Replay Protected Memory Block
- 
HW Reset Signal
- 
Task management operations
- 
Power management operations
