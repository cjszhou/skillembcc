---
spec: M-PHY
spec_version: "v5.0"
section: "4.4-4.5"
title: "4.4 Overview of Concept, Features, and Options ... 4.5 Line Coding"
parent_sections: ["4 Architecture and Operation"]
pdf_pages: "33-35"
printed_pages: "13-15"
has_tables: false
figures: ["4"]
---

# 4.4 Overview of Concept, Features, and Options

This document encompasses the full specification of LANEs, including transmitters (M-TX) and receivers (M-RX), and interconnect (LINE), to support the required set of data transmission, power saving, and control states. Furthermore, this document defines some constraints on options and operation between transmitter and receiver MODULEs within a single M-PORT. A MODULE is specified by the characteristics that can be observed on its PINs. Therefore, M-TX and M-RX operation is fully characterized by the sequence of LINE states. All allowed sequences of LINE states are structured into MODULE states and modes, which are specified by means of state machines in subsequent sections. Detailed electrical characteristics of a MODULE are covered in Section 5. Data transfer occurs in BURSTs, which can be either in High-Speed mode (HS-MODE) or Low-Speed mode (LS-MODE). There are two fundamentally different types of MODULEs, denoted as Type-I and Type-II, depending on the signaling scheme used in LS-MODE. A Type-I MODULE employs PWM signaling, while a Type-II MODULE uses system-clock synchronous, NRZ signaling (denoted by “SYS”). This implies differences in the sequence of LINE states and state machines for an M-TX and an M-RX, as well as in the LINE performance constraints. Therefore, PWM and SYS signaling are mutually exclusive, and only one of the two signaling schemes shall be selected for an application. Note that both Type-I and Type-II MODULEs require a shared reference clock between the two ends of the LINE. Note that Type-I and Type-II MODULEs are not interoperable. However, implementations may support both types of MODULEs in order to enable hardware reuse. All MODULEs in an M-PORT shall support LS-MODE, utilizing either the PWM or SYS signaling scheme depending on the M-PORT type. For PWM signaling (Type-I), there is only one supported (mandatory) GEAR which is PWM-G1, ranging from 3 to 9 Mbps. All MODULEs in an M-PORT shall support HS-MODE. HS-MODE includes a default GEAR (HS-G1) and four optional GEARs (HS-G2, HS-G3, HS-G4, and HS-G5) at incremental 2x higher rates. Each GEAR includes two data rates for EMI mitigation reasons, e.g. HS-G1 supports 1.25 Gbps and 1.45 Gbps. For the two M-PORT types, HS-MODEs are functionally equal, and very similar regarding signal The HS unit interval is defined as 𝑈𝑈𝑈𝑈𝐻𝐻𝐻𝐻= 𝐷𝐷𝐷𝐷𝐻𝐻𝐻𝐻, where 𝑈𝑈𝑈𝑈𝐻𝐻𝐻𝐻 is the HS unit interval and 𝐷𝐷𝐷𝐷𝐻𝐻𝐻𝐻 is the high specifications. speed data rate. Support for an optional GEAR in HS-MODE requires support for all GEARs below it, down to the default GEAR. In the default configuration, M-RX shall terminate the LINE in HS-BURST and in all other states shall leave the LINE unterminated. Optionally, LS-BURST may be operated with termination. Capabilities and settings for each GEAR are handled by configuration, which is specified in Section 4.8. During power-saving states the M-RX shall leave the LINE unterminated. An M-TX can have two different drive strengths, which implies a large amplitude or a small amplitude on the PINs. An M-TX shall support at least one of the two possible drive strengths. The drive strength setting holds for all operating states simultaneously, so changing it adapts the signaling levels of all LINE states. An M-TX that supports both drive strengths shall use Large Amplitude as the default setting. The different options are depicted in Figure 4, where the selected set of options of every M-TX and M-RX shall map onto a contingent part of the figure. The different types result in two option diagrams (and two state machines) intended for different applications. The functional options like supported modes, GEARs, and I/O settings shall be available for read-out in a capability registry for configuration purposes. In combination with a configuration protocol of a higher level specification, this enables interoperability between M-PORTs of the same type, while allowing operation up
to the highest commonly supported GEAR and the most optimal commonly supported settings. This configuration process is conceptually specified in Section 4.8.1. Besides functional options, there are also a number of programmable parameters. These parameters shall not be mandated or defined at a fixed value by the protocol or application specifications. They are meant only for design and performance optimizations. Examples of this are programmable Slew-Rate-Control for HS-MODE and programmable timer intervals to optimize timing for actual LINE length, and PHY hardware capabilities. The complete list of options and programmable parameters can be found in Section 7.4.
M-PHY Type-I MODULE M-PHY Type-II MODULE


![Figure 4 — Functional Options for MODULEs in Type I and Type II M PORTs](images/fig-4.png)

**Figure 4 — Functional Options for MODULEs in Type I and Type II M PORTs**


### 4.5 Line Coding

All information communicated inside BURST states shall be 8b10b encoded [IBM01] according to the data and control symbols assignments prescribed in this section.
