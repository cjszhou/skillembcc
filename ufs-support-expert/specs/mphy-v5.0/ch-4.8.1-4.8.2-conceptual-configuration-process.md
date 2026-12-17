---
spec: M-PHY
spec_version: "v5.0"
section: "4.8.1-4.8.2"
title: "4.8.1 Conceptual Configuration Process ... 4.8.2 Configuration Parameters"
parent_sections: ["4 Architecture and Operation", "4.8 Configuration"]
pdf_pages: "69-71"
printed_pages: "49-51"
has_tables: true
figures: ["18"]
---

# 4.8.1 Conceptual Configuration Process

Following an OFF state, or a LINE-RESET, a MODULE operates with default configuration settings. Under default operation the Protocol can retrieve MODULE capabilities, arbitrate more optimal configuration settings, then directly change OFFLINE settings, or make a change request for INLINE settings. This process consists of the following steps:
- 
DISCOVERY
- 
Read MODULE capabilities, and determine desired, commonly supported configuration settings.
- 
PHY CONFIG
- 
Request to change MODULE configuration settings.
- 
EFFECTUATE
- 
Update the MODULE configuration settings. To support the configuration process, the following four registries are anticipated:
- 
CAPABILITY registry; contains the capability information for a given MODULE.
- 
STATUS (also known as INLINE-SET) registry; contains effectuated INLINE configuration settings. These configuration settings are updated from the INLINE-CR registry by the MODULE upon an RCT.
- 
INLINE-CR registry, (shadow registry for the INLINE-SET registry); logs change requests for configuration settings of INLINE parameters, that is, settings that immediately impact actual signaling.
- 
OFFLINE-SET registry; contains configuration settings that do not directly impact signaling, and are therefore immediately effectuated with issuing of M-CTRL-CFGREADY.request. An RCT for effectuating these attributes is not required. The nature of a configuration setting, whether it is INLINE or OFFLINE, depends on the mode of operation. Each MODULE within a SUB-LINK may have its own set of registries, or an M-PORT implementation may combine common configuration settings, depending on the specific LINK composition. The implementation of the anticipated registries is outside the scope of this document. The configuration process is detailed in the following sections.

##### 4.8.1.1 Configuration

Figure 18 illustrates the information flow for a dual-simplex LINK, along with the steps of the configuration process for that LINK.

|  |
|---|
| LANEs in BURST-MODE The protocol writes the newly arbitrated settings to the INLINE-CR and OFFLINE-SET registries. |
|  |
| All LANEs to SAVE state Once the MODULE enters a SAVE state; the MODULE updates the INLINE-SET from the INLINE-CR registry. |


| Local Protocol | INLINE-CR | INLINE-SET | INLINE-SET | INLINE-CR |
|---|---|---|---|---|
|  | M-TX M-RX INLINE-CR INLINE-SET INLINE-SET INLINE-CR |  |  |  |
|  |  |  |  |  |
|  | M-RX M-TX |  |  |  |


![Figure 18 — Configuration Steps for LANE](images/fig-18.png)

**Figure 18 — Configuration Steps for LANE**


#### 4.8.2 Configuration Parameters

Configuration attributes for MODULEs are listed in Section 7.4.
