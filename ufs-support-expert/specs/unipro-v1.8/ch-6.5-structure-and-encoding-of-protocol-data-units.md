---
spec: UniPro
spec_version: "v1.8"
section: "6.5"
title: "6.5 Structure and Encoding of Protocol Data Units"
parent_sections: ["6 Data Link Layer (L2)"]
pdf_pages: "176-177"
printed_pages: "154-155"
has_tables: false
figures: ["54"]
---

# 6.5 Structure and Encoding of Protocol Data Units

DL Layer PDUs (DL_PDUs), or Frames, consist of a series of 17-bit symbols encoded as Data symbols or Control symbols as defined in Section 6.5.1 and Section 6.5.2, respectively. The most significant bit of a symbol is used to distinguish Data symbols from Control symbols. These symbols use different PA Layer Service Primitives to cause the PA Layer to use the appropriate encoding scheme suited to the underlying PHY. Note that this does not mean that these 17-bit symbols pass across the Link. The PHY Adapter Layer or PHY Layer can translate the symbols using a suitable encoding scheme. The DL Layer supports two categories of Frames: Data Frames and Control Frames. Data Frames are used to transfer data between two DL Layers located on different UniPorts. Control Frames are used for flow control and reliability. Figure 54 shows the supported Frames and also the derived Frames, where the highlighted boxes each

![Figure 54 — Control and Data Frames Taxonomy](images/fig-54.png)

**Figure 54 — Control and Data Frames Taxonomy**

The DL Layer shall support Data Frames of at least one Traffic Class. If both TCs are supported, the DL Layer shall support Data Frames of two Traffic Classes with different priorities. These Frames always have a Start of Frame (SOF) symbol, one or more data bytes, possibly a padding byte, an End of Frame (EOF_EVEN or EOF_ODD) and an error protection symbol. The Frame length is flexible for each Traffic Class (see Section 6.8), but the maximum Frame length is limited to DL_SYMBOL_MTU symbols (excluding SOF symbol, EOF_EVEN or EOF_ODD symbol, COF and CRC symbols). Additionally, each Traffic Class possesses a separate AFC Frame and, for all Traffic Classes, a common NAC Frame. These Control Frames are different from the Data Frames as they do not have SOF and EOF_EVEN or EOF_ODD symbols. ESC_DL together with Control Symbol Type acts as start of a Frame for respective Control Frame. Each Control Frame is of fixed length, which depends on its type. These Control Frames may be transmitted during Data Frames, i.e. they can preempt Data Frames, depending on the priority rule (see Section 6.6.4). Transmission gaps within Data Link Layer Frames resulting in the PHY inserting PHY Idle symbols while in HS mode should be avoided.
