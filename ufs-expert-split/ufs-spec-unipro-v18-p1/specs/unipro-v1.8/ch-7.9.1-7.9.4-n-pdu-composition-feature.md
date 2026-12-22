---
spec: UniPro
spec_version: "v1.8"
section: "7.9.1-7.9.4"
title: "7.9.1 N_PDU Composition Feature ... 7.9.4 Discard N_PDU Feature"
parent_sections: ["7 Network Layer (L3)", "7.9 Protocol Features"]
pdf_pages: "228-230"
printed_pages: "206-208"
has_tables: true
figures: ["78", "79"]
---

# 7.9.1 N_PDU Composition Feature

| Used Service Primitive | Selected N_PDU Type | Remarks |
|---|---|---|
| N_DATA_SHDR | DT SH N_PDU | Data Short Header Network Protocol Data Unit |

This feature is responsible for the composition of Network Protocol Data Units (N_PDUs). As depicted in Figure 78, this feature constructs and adds a L3 header to the provided N_SDU to form an N_PDU. The header consists of different fields specified in Section 7.8.2. For the construction of the N_PDU additional control information is needed, called Protocol Control Information (PCI). The PCI is obtained from local layer-specific state information and parameters given by means of Service Primitive requests.

![Figure 78 — Network Layer Composition Process](images/fig-78.png)

**Figure 78 — Network Layer Composition Process**


#### 7.9.2 N_PDU Decomposition Feature

This feature is responsible for the decomposition of the N_PDUs. The decomposition feature extracts header information of received Packets and uses additionally layer-specific local state information to form the Protocol Control Information.

![Figure 79 — Network Layer Decomposition Process](images/fig-79.png)

**Figure 79 — Network Layer Decomposition Process**

The user-data is obtained from the N_SDU field. The user-data and parts of the PCI shall be provided to the Network Service User by means of the appropriate Service Primitive indications. For the construction of the PCI, the Header Format Analysis feature is used.

#### 7.9.3 Header Format Analysis Feature

The feature shall determine the incoming N_PDU type and shall perform decoding of the DestDeviceID_Enc field. The N_PDU type is determined by the L3s field and identifies the appropriate Service Primitive indication to call, either N_DATA_SHDR.ind (L3s = 1) or N_DATA_LHDR_TRAP.ind (L3s =0). An N_PDU with L3s=0 is forwarded unmodified to the Layer 3 extension as described in Section 7.12. The fields of an N_PDU with L3s=1 are extracted as described in Section 7.8.2, and the N_PDU is processed as follows:
- If N_DeviceID_valid is set to TRUE, the DeviceIDOffset parameter shall be computed from the
DestDeviceID_Enc field specified by the following formula: DeviceIDOffset = DestDeviceID_Enc – N_DeviceID
- If N_DeviceID_valid is set to FALSE, the DeviceIDOffset parameter shall be set to ‘0’.
The resulting value of DeviceIDOffset shall be provided to the Transport Layer via the N_DATA_SHDR.ind primitive.

#### 7.9.4 Discard N_PDU Feature

In case of any occurrences of the situations defined by L3DiscardReasonCode listed in Table 57, the Network Layer shall perform all actions necessary to free up any resources used for the particular affected process.
