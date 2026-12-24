---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.8.1-5.8.3"
title: "5.8.1 Offset 100h: CCAP – Crypto Capability ... 5.8.3 x-CRYPTOCFG – Crypto Configuration X"
parent_sections: ["5 UFS Host Controller Register Interface", "5.8 Crypto Registers"]
pdf_pages: "58-62"
printed_pages: "48-52"
has_tables: true
figures: ["9"]
---

# 5.8.1 Offset 100h: CCAP – Crypto Capability

The CCAP register provides information about the capabilities of the host controller’s cryptographic hardware.  This register is valid only in controllers supporting cryptographic operations (CAP.CS = 1). If CAP.CS = 0, this register is reserved.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:24 | RO | Impl Spec | Configuration Array Pointer (CFGPTR): An offset pointer to the base of the Configuration Array (x-CRYPTOCFG registers), in 256B units. CFGPTR value shall be larger than 04h, so that it does not conflict with the x- CRYPTOCAP array The address for entry x of the x-CRYPTOCFG array is calculated as follows: ADDR (x-CRYPTOCFG) = UFS_HCI_BASE + CFGPTR*100h + x*80h |
| 23:16 | RO | 0 | Reserved. |
| 15:08 | RO | Impl Spec | Configuration Count (CFGC): The maximum number of configurations supported by the host controller. The actual number of configurations is equal to (CFGC+1). The minimum number of configurations supported is 1 (CFGC = 00h). The maximum number of configurations supported is 256 (CFGC = FFh). |
| 07:07 | RO | 0 | Reserved |
| 06:00 | RO | Impl Spec | Crypto Capabilities (CC): The number of crypto capabilities that the host controller provides. The values allowed are between 1 and 127.<br>1: 1 Capability<br>2: 2 Capabilities …<br>127: 127 Capabilities |


#### 5.8.2 x-CRYPTOCAP – Crypto Capability X

A Crypto Capability defines a set of properties associated with a crypto algorithm. Crypto Capabilities are organized as a continuous register array, starting at offset 104h. Each entry of the x-CRYPTOCAP array provides information of one Crypto Capability. The entry for Crypto Capability i is located in offset 104h+ i*4h from the UFS HCI base address. Crypto Capability #0 shall be located in offset 104h. Crypto Capability #126 (if implemented) shall be located in offset 2FCh. When the host controller implements a number of Crypto Capabilities as declared in CCAP.CC field, these Crypto Capabilities shall be organized in entries 0 through CC-1 of x-CRYPTOCAP array. Entries beyond CCAP.CC-1 are not valid and shall be ignored by software. Each entry of the x-CRYPTOCAP array shall have the following register mapping.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:24 | RO | 0 | Reserved. |
| 23:16 | RO | Impl Spec | Key Size (KS): Specifies Key Size in bits used by this algorithm. KS Key Size in Bits<br>00h Reserved<br>01h 128 bits<br>02h 192 bits<br>03h 256 bits<br>04h 512 bits<br>05h-FFh Reserved |
| 15:08 | RO | Impl Spec | Supported Data Unit Size Bitmask (SDUSB): Specifies the data unit sizes supported by the capability, in bitmask encoding. When bit j in this field (j = 0..7) is set, data unit size of 512*2j bytes is supported. Bit 0 indicates 512B, bit 1 indicates 1KB, ..., bit 7 indicates 64 KB. One or more bits in this field may be set. For example, if sizes 1KB, 4KB, and 16KB are supported by the capability, then SDUSB = 00101010b (= 2Ah). |
| 07:00 | RO | Impl Spec | Algorithm ID (ALGID): The identification code of the crypto algorithm according to the following table. ID code Algorithm<br>00h AES-XTS<br>01h Microsoft BitlockerTM AES-CBC<br>02h AES-ECB<br>03h ESSIV-AES-CBC<br>04h-7Fh Reserved<br>80h-FFh Vendor specific |


| KS | Key Size in Bits |
|---|---|
| 00h | Reserved |
| 01h | 128 bits |
| 02h | 192 bits |
| 03h | 256 bits |
| 04h | 512 bits |
| 05h-FFh | Reserved Supported Data Unit Size Bitmask (SDUSB): Specifies the data unit sizes supported |


| ID code | Algorithm |
|---|---|
| 00h | AES-XTS |
| 01h | Microsoft BitlockerTM AES-CBC |
| 02h | AES-ECB |
| 03h | ESSIV-AES-CBC |
| 04h-7Fh | Reserved |
| 80h-FFh | Vendor specific |


#### 5.8.3 x-CRYPTOCFG – Crypto Configuration X

Crypto Configurations enable host software to instantiate a Crypto Capability with a key. Crypto Configurations are organized as a continuous register array, starting at the offset declared in CCAP.CFGPTR. Each entry of the x-CRYPTOCFG array contains information of one Crypto Configuration. The size of each entry is 128 Bytes (1024 b). The entry for Crypto Configuration x is located in address UFS_HCI_BASE + CCAP.CFGPTR*100h + x*80h. Crypto Configuration #0 shall be located in address UFS_HCI_BASE + CCAP.CFGPTR*100h. When the host controller implements a number of Crypto Configurations as declared in CCAP.CFGC field, these Crypto Configurations shall be organized in entries 0 through CFGC of x-CRYPTOCFG array. Entries beyond CFGC are not valid and shall be ignored by software. The layout of each entry in the x-CRYPTOCFG array is shown in Figure 9. All entries in x-CRYPTOCFG array shall have the following register mapping.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 1023:576 | RO | 0 | Reserved. |
| 575:560 | RW | Impl Spec | Vendor-Specific Bits (VSB): This field is used by software to enable host-specific features associated with the Crypto Configuration. |
| 559:552 | RO | 0 | Reserved. |
| 551:544 | RO | 0 | Reserved for Multi-Host Related Functions |
| 543 | RW | 0 | Configuration Enable (CFGE): This field is used by software to enable/disable a Crypto Configuration usage • 0b – Configuration Disabled. Transactions using this Crypto Configuration (UTRD.CCI field) shall be terminated with error by host controller (OCS = INVALID_CRYPTO_CONFIG) • 1b – Configuration Enabled. Transactions using this Crypto Configuration (UTRD.CCI) field can be executed |
| 542:528 | RO | 0 | Reserved. |
| 527:520 | RW | 0 | Crypto Capability Index (CAPIDX): Specifies the index of the Crypto Capability to be used for this configuration. Values allowed are between 0 and CCAP.CC-1 |
| 519:512 | RW | 0 | Data Unit Size (DUSIZE): Size of data unit used with this configuration, encoded in one-hot encoding, analogous to bitmask used in CRYPTOCAP.SDUSB field. When bit j in this field (j = 0..7) is set, a data unit size of 512*2j bytes is selected. Bit j may be set only if the same bit is also set in the SDUSB field of the capability referenced in CAPIDX field. |
| 511:000 | WO | Impl Spec | Crypto Key (CRYPTOKEY): Specifies the key to be used for this configuration. The specific key layout is defined according to the Key Size and Algorithm specified in the Crypto Capability with index value specified in CAPIDX. When configuring CRYPTOKEY field software shall write the entire key from DW0 to DW15, sequentially, in one atomic set of operations. The unused regions of CRYPTOKEY according to the selected Key Size and Algorithm shall be written with zeros by Software. |


|  | 31 | 24 | 23 16 Reserved VSB[15:0] | 15 CRYPTOKEY [511:0] CAPIDX | 8 7 0 |
|---|---|---|---|---|---|
| DW0 |  |  |  |  |  |
| DW1 |  |  |  |  |  |
| DW2 |  |  |  |  |  |
| … |  |  |  |  |  |
| DW15 |  |  |  |  |  |
| DW16 | CFG E |  |  |  | DUSIZE |
| DW17 |  |  |  | Reserved | Reserved for MultiHost |
| DW18 |  |  |  | Reserved |  |
| DW19 |  |  |  |  |  |
| DW20 |  |  |  |  |  |
| … |  |  |  |  |  |
| DW31 |  |  |  |  |  |


![Figure 9 — – x-CRYPTOCFG Array Entry Layout](images/fig-9.png)

**Figure 9 — – x-CRYPTOCFG Array Entry Layout**

