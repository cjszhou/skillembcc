---
spec: UniPro
spec_version: "v1.8"
section: "4.7.5-4.7.6"
title: "4.7.5 L1.5 Automatic Capability Discovery (M-PHY only) ... 4.7.6 PHY Testing"
parent_sections: ["4 Architecture Overview (informative)", "4.7 PHY Adapter Layer (L1.5)"]
pdf_pages: "45-46"
printed_pages: "23-24"
has_tables: false
figures: []
---

# 4.7.5 L1.5 Automatic Capability Discovery (M-PHY only)

When an M-PHY based Link is initialized, L1.5 automatically explores the capabilities of both directions of the Link. This results, for example, in L1.5 at both ends of the Link setting two gettable Attributes known as PA_MaxRxPWMGear and PA_MaxRxHSGear. These capability Attributes reside only at the RX end of the Link (they are not duplicated like the previously discussed Critical Attributes) and accurately portray the highest Gear settings in which the Link can operate. As an example, assume that in one particular direction, the TX can handle PWM-G1 and PWM-G2 and the RX can in itself handle PWM-G1, PWM-G2 and PWM-G3. This fact is automatically discovered by L1.5, which then proceeds to degrade the value of PA_MaxRxPWMGear from an initial value of three (RX capability) down to two (TX capability, the lower of the two values). The resulting value of PA_MaxRxPWMGear may be optionally de-rated further by the Application, e.g. software, if it knows about other limitations such as Basic Optical Media Convertors. A similar discovery process also sets PA_MaxRxHSGear. Although this Attribute pair is only located in a receiver (thus a total of four Attributes spread over two Devices), a request to put a Link in a specific state is checked for correctness. For example, if an attempt is made to put a Link in the following state: TX: RATE Series A, Lanes=2, HS-GEAR=2, PWM-GEAR=1, PowerMode=HS RX: RATE Series A, Lanes=1, HS-GEAR=1, PWM-GEAR=3, PowerMode=PWM the request is automatically checked and, if the request is impossible to execute, L1.5 returns an error code and leaves the Link in a well-defined, and operable, state.

#### 4.7.6 PHY Testing

The M-PHY [MIPI02] can be operated in PHY test-mode that differs from the normal operation mode. To be able to define a generic way to test the M-PHY, a controllable state machine, that can generate and send certain patterns is used. The test pattern are encapsulated into PACP frames and analyzed by the receiver side.
