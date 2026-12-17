---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "4.1-4.3"
title: "4.1 Outside of Scope ... 4.3  Transfer Request Interface"
parent_sections: ["4  Architectural Overview"]
pdf_pages: "15-19"
printed_pages: "5-9"
has_tables: true
figures: ["2", "3"]
---

# 4.1 Outside of Scope

This standard does not contain information relevant to implementation of the UFS Interconnect as this is wholly described in the MIPI UniPro Specification [MIPI-UNIPRO]. This standard can be applied to any system bus interface. However, this standard does not define a system bus that may be used in an UFS Host Controller implementation.

### 4.2  Interface Architecture

UFS host software uses a combination of a host register set and Transfer Request Descriptors in system memory to communicate with host controller hardware. Figure 2 illustrates a conceptual block diagram of UFS Host Controller Interface. In Version 4.0, the HCI spec added Multi-Circular Queue (MCQ) definition to improve UFS storage performance. To support UFS3.1 device, the legacy single Doorbell definition via UTP Transfer Request List will continue to exist and operate independent of Multi-Circular Queue definition. However, only one should be active during operation, either Single Doorbell, or MCQ. As Figure 2 highlighted, MCQ will have its own capabilities register, and its own config, status, attributes, and interrupt registers. Please refer to 4.4.1, Circular Queue Definition, and clause 5, UFS Host Controller Register Interface, for more details.
|  |
|---|
|  |
| Data buffer Data buffer |
|  |
| Data buffer Data buffer |


![Figure 2 — General Architecture of UFS Host Controller Interface.](images/fig-2.png)

**Figure 2 — General Architecture of UFS Host Controller Interface.**

UFSHCI defines two interface spaces.
- 
MMIO Space. In this space, a set of hardware registers are defined as the host controller interface to system software. It is normally implemented as Memory-Mapped I/O (MMIO) space, consisting of three types of registers: o Host Controller Capability Registers. These registers provide description of host controller capabilities. They include UFS standard version, the size of the command queue the host controller supported, and host controller identification data. o MCQueue Capability Register. These registers provide description of host controller capabilities specific for the Multi-Circular Queue. o Runtime and Operation Registers. These include support for the following:
- 
Interrupt configuration. These registers provide an interface for host SW to enable/disable interrupt and status of the interrupts.
- 
Host controller status. This register shows the status of the host controller and allows host software to initialize/deactivate the host controller.
- 
UTP Transfer request list management. These registers provide an interface to UTP Transfer Request List. These registers are used for QT = 0 and are not used when QT = 1.
- 
UTP Task Management request lists management. These registers provide an interface to UTP Transfer Request List.
- 
UIC Command Registers. These registers provide an interface for UniPro configuration and control.
- 
MCQueue configuration register. This register define how Multi-Circular Queue can be use & the associate attributes.
- 
MCQueue attribute registers. These registers define attributes per circular queues.
- 
MCQ registers. These registers define base address, head & tail pointers, priorities, Queue size, and CQ mapping to SQ. o Vendor Specific Registers. These registers are defined by vendors.
- 
Host Memory Space. This space includes data structures that provide description of the commands for execution and the data buffers which are a part of each command. The data structures and data buffers are application protocol specific (UTP).

### 4.3  Transfer Request Interface

Figure 3 illustrates a A UFS Host System is composed of a number of hardware and software layers. conceptual block diagram of the building block layers in a host system.

![Figure 3 — A Conceptual Block Diagram of UFS Host System](images/fig-3.png)

**Figure 3 — A Conceptual Block Diagram of UFS Host System**

This standard defines a set of registers and data structures that work in concert with UFS host SW to implement the four service access points (SAPs) as described in Figure 3: UIO_SAP, UDM_SAP, UTP_CMD_SAP and UTP_TM_SAP. Refer to [UFS], UFS Standard for the definition of the service access points. To manage the communication between host SW and the UFS devices attached, the host controller provides three independent interfaces that host software uses to send a transfer request.
- 
UTP Transfer Request List. This list is used by host software to implement UTP_CMD_SAP and UDM_SAP. o UTP_CMD_SAP includes support for the following command types:
- 
All INCITS T10 draft standard functionality adopted by UFS.
- 
Native UFS command set. o UDM_SAP includes support for the following command types:
- 
Device management function via QUERY REQUEST UPIU/QUERY RESPONSE UPIU and NOP IN/NOP OUT UPIU. The list consists of a data structure called UFS Transfer Request Descriptor (UTRD). UTRD describes a command to be executed and the data associated it. UFS host SW issues a command to the host controller by placing a UTRD on the List then rings the Host Controller doorbell for the list. Commands are dispatched for execution by the UFSHCI in the order that they are placed on the List even though they may be completed out of the order. The host controller acts on behalf of host processor to manage all the data transfer operations associated with the command.  All commands could result in a Command Completion interrupt or status field of the UTRD for the command in the List being updated. UFS SW may add commands to the List while it is running.  The host controller supports interrupt aggregation, such that a single command completion interrupt is generated for a pre-defined number of command completions.
- 
UTP Task Management Request List. This list is used by host software to implement UTP_TM_SAP. The List consists of a data structure called UFS Task Management Request Descriptor (UTMRD). UTMRD describes a task management function that host software wants the attached device to execute. All the Task Management Requests will be prioritized over the transfer requests listed in UTP Transfer Request List as described above. UFS host SW issues a task management function to the host controller by placing a UTMRD on the List then rings the Host Controller doorbell for the list.  Functions are dispatched for execution by the UFSHCI in the order that they are placed on the List even though they may be completed out of the order.  All task management functions could result in a Request Completion interrupt or status field of the UTMRD for the function in the List being updated. UFS SW may add task management function to the List while it is running.  Interrupt aggregation is not supported for this list.
- 
UIC Command Register. This register set is used by host software to execute a UIC command directly.
