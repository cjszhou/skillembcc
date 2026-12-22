---
spec: JESD220G
spec_version: "UFS 4.1"
section: "A.1-A.2"
title: "A.1 Overview ... A.2 Method Outline"
parent_sections: ["Annex A (Informative) Dynamic Capacity Host Implementation Example"]
pdf_pages: "520-521"
printed_pages: "500-501"
has_tables: true
figures: []
---

# A.1 Overview

This standard defines the Dynamic Capacity feature to enable a UFS device to regain at least partial functionality at the end-of-life where the defect level of the storage medium has accumulated to the point where the device can no longer maintain normal functionality. Dynamic Capacity operation allows the device, at the direction of the host system, to remove physical memory resources from the resource pool dedicated for data storage and re-task the resources for device internal utility, thus restoring device functionality. The net result of the Dynamic Capacity operation is a reduction of the usable storage space in the physical medium while the logical address space remains the same as before – i.e., the physical storage is less than the logical address space. It is the responsibility of the host system to keep track of the reduction in physical storage to maintain normal operation in its file system. This application note outlines a method for the host file system to account for the reduction in physical storage with minimal impact. A.2

### A.2 Method Outline

1. The host system receives notification from the device in the Device Information parameter in Response UPIU that the device requires physical memory to be freed up from the storage space to continue operation. 2. The host reads the bDynCapNeeded[LUN] attributes and the bOptimalWriteBlockSize parameter in the Device Descriptor to determine how much physical memory resources needs to be freed up in each logical unit. 3. The host identifies the logical block address range(s) in the file system where the data can be discarded/erased to free up the physical memory resources. The host then uses the UNMAP command to unmap (deallocate) the LBA range(s), and initiates the Dynamic Capacity operation by setting the fPhyResourceRemoval flag and resetting the UFS device. 4. The host can mark the particular LBA range(s) as unusable in its file system by the means of dummy file(s) to ensure these LBA’s will not be used in future write operations. The unusable LBA’s marked by dummy file(s) match the reduction of physical storage, therefore from the host system perspective, the file system is intact. 5. The host can further backup the unusable LBA information by storing the information in the system area in case the file system of the main data storage logical unit is corrupted.
Annex B (Informative) Reference Clock Measurement Procedure
In order to verify that the Jitter of the Reference Clock meets the requirements of Table 6.4, two procedures are outlined in this annex, one for the measurement of the Random Jitter, the other for the measurement of the Deterministic Jitter. Previous versions of this standard used the phase noise parameter as a measure of the quality of the reference clock signal. This parameter has been converted to random RMS jitter in this version of the standard so that it can be measured with a real-time Digital Storage Oscilloscope’s (DSO) jitter separation tool.

### B.1  Random RMS Jitter Measurement Procedure

The Table B.1 represents the maximum random RMS jitter amount by different UFS reference clock frequencies. Table B.1 — Maximum Random RMS Jitter Amount

| Reference Clock Frequency [MHz] | Integrated Phase Noise Power (Max) [dBc] | RMS Jitter (Max) [ps] |
|---|---|---|
| 19.2 | -66 | 5.9 |
| 26.0 | -66 | 4.6 |
| 38.4 | -66 | 3.5 |
| 52.0 | -66 | 2.8 |

In order to comply with the UFS Standards’ jitter parameters, it is mandated that the random RMS jitter value of the DSO shall be less or equal than the value of Table B.1. To perform this test that complies with the phase noise parameter, it is recommended to use the TIE (time interval error) bandpass filter that is directly correlated to the specification, from 50 kHz to the Nyquist frequency of the reference clock, when extracting random RMS jitter value. Note that, to correlate measurement difference between phase noise measurement equipment and jitter measurement equipment (DSO), the DSO should have a bandwidth limit to 2GHz so that DSO cannot add noise from wider bandwidth input above 2GHz, the DSO has a sampling rate between 10Gsa/s to 20Gsa/s. For consistency purpose, it is necessary to specify what kind of reference clock waveforms are to be used for this measurement. The reference clock can be a burst type of waveform or a continuous type of waveform depending on the operation, this measurement should be performed while DUT sends a continuous reference clock signal and acquires at least 500Kcycles of the clock period. Note that this test is required for the DUT that supports HS G ear 3, 4, and 5 speed only. When DUT operates at HS Gear5 speed, the 19.2MHz and 26.0 MHz reference frequencies shall not be used, so the test is performed on the 38.4MHz and the 52.0 MHz reference cases. The value of the reference clock’s random RMS jitter for all supported reference clock frequency should be less than or equal to the maximum value specified in Table B.1, above in order to be considered conformant. Test Setup See B.4.
