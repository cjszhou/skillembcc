---
spec: JESD220G
spec_version: "UFS 4.1"
section: "5.2-5.4"
title: "5.2 UFS System Model ... 5.4 UFS Interconnect (UIC) Layer"
parent_sections: ["5 UFS Architecture Overview"]
pdf_pages: "32-33"
printed_pages: "12-13"
has_tables: false
figures: ["5.4"]
---

# 5.2 UFS System Model

Figure 5.4 shows an example of UFS system. It shows how a UFS host is connected to a UFS device, the position of UFS host controller and its related UFS HCI interface.

![Figure 5.4 — UFS System Model](images/fig-5-4.png)

**Figure 5.4 — UFS System Model**

The UFS host consists of the application which wishes to communicate with the UFS device. It communicates with the device using the UFS driver. The UFS driver is meant for managing the UFS host controller through the UFS HCI (UFS Host Controller Interface). The UFS HCI is basically a set of registers exposed by the host controller. Figure 5.4 also indicates the UFS interface between the UFS host and the UFS device. The UFS ‐PHY is Interconnect (UIC) Layer consists of MIPI UniPro and MIPI M-PHY. The physical layer M differential, dual simplex PHY that includes TX and RX pairs. Potential UFS devices can be memory card (full size and micro size), embedded bootable mass storage devices, IO devices, etc. A UFS device is comprised of multiple logical units, a device manager and descriptors. The device manager performs device level functions like power management while the logical unit performs functions like read, write etc. The descriptors are meant for storage of configuration related information.

### 5.3 System Boot and Enumeration

The system boot from a bootable UFS device will initiate after power up when the UFS InterConnect Layer (MIPI M-PHY and UniPro) has completed its boot sequence. The boot code can be read from the appropriate boot logical unit, or as desired, boot ROM code can re-configure MIPI M-PHY and UniPro to appropriate setting before reading the boot code. Multiple boot logical units may be available in a UFS device. However, only one boot logical unit will be active at power-up. Appropriate descriptors are available to configure the boot process. During boot, accesses to boot logical unit are supported via SCSI commands.

### 5.4 UFS Interconnect (UIC) Layer

UFS interconnect layer is composed by MIPI UniPro, which provides basic transfer capabilities to the upper layer (UTP), and MIPI M-PHY, adopted as UFS physical layer.
