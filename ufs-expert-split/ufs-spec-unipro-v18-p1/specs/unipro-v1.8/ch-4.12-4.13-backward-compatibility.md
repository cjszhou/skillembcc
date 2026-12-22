---
spec: UniPro
spec_version: "v1.8"
section: "4.12-4.13"
title: "4.12 Backward Compatibility ... 4.13 Supported Topologies"
parent_sections: ["4 Architecture Overview (informative)"]
pdf_pages: "52-52"
printed_pages: "30-30"
has_tables: false
figures: []
---

# 4.12 Backward Compatibility

UniPro v1.8 is a feature upgrade to UniPro v1.61. Every Device architecture representing a UniPro v1.61 implementation will be able to communicate with any architecture representing a UniPro v1.8 implementation based on the feature set that is defined in common between both versions. However, downgrading UniPro v1.8 to communicate with earlier versions of UniPro is not always automated, and may inflict configuration restrictions and/or require application layer intervention. This version of the UniPro specification gives up backward compatibility to UniPro Versions v1.41.00 and earlier.

### 4.13 Supported Topologies

Although Switches for routing in Networks are not supported in this version of UniPro, UniPro is designed to support Networks of Devices. UniPro Networks are symmetrical in that Endpoints are peer Devices during normal operation. In principle, any Device can take the initiative to start sending data to any other Device on the Network. There is thus no Master/Slave distinction at the UniPro stack level.
