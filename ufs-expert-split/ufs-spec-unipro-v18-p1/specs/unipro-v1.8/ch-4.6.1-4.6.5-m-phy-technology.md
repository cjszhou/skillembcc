---
spec: UniPro
spec_version: "v1.8"
section: "4.6.1-4.6.5"
title: "4.6.1 M-PHY Technology ... 4.6.5 L1 Idles"
parent_sections: ["4 Architecture Overview (informative)", "4.6 Physical Layer (L1)"]
pdf_pages: "39-42"
printed_pages: "17-20"
has_tables: false
figures: []
---

# 4.6.1 M-PHY Technology

In UniPro version 1.8, the use of M-PHY [MIPI02] is mandated for chip-to-chip interconnections. In the context of use with UniPro, M-PHY is used in a dual-simplex, high bandwidth serial link that employs a low-swing, differential signaling technique for high speed communication. Unidirectional PHY Links are not supported because various higher protocol layers require return information, e.g. for flow control.

##### 4.6.1.1 Supported M-PHY Capabilities

M-PHY supports different configurations for the forward and reverse directions of the Link. The following configurations for an M-PHY-based Link are supported by UniPro:
- Both directions are assumed to have independent reference clocks (UniPro only supports Type-I
M-PHY)
- Both directions can be in HS_MODE, both directions can be in PWM-MODE, or one direction is
in HS_MODE and one direction in PWM-MODE
- Both directions may be used with different HS-GEAR or PWM-GEAR settings
- Both directions have to use the same HS RATE Series setting
- Both directions may have a different number of Data Lanes
- Basic Optical Media Converters are supported as optional
- Advanced Optical Media Converters are not supported. UniPro does not mandate the
implementation of the M-PHY state LINE-CFG, nor does UniPro make use of the LINE-CFG state, should it be part of the M-PHY implementation.
- M-PHY line termination and drive strength can be controlled

#### 4.6.2 L1 Symbol Encoding

In order to support UniPro, the PHY protocol layer needs to provide symbol encoding for the byte stream. This symbol encoding feature is needed to allow higher protocol layers to use special symbols, e.g. to denote the start of a Packet, that can be distinguished from payload symbols.

##### 4.6.2.1 M-PHY and Symbol Encoding

The symbol encoding technique that UniPro uses for M-PHY is defined in Section 4.5 of [MIPI02]. In this well-known 8b10b coding scheme, every byte is converted to ten bits with a guaranteed maximum of five successive zero or one bits on the wire. The M-PHY symbol encoding technique of the M-PHY is complemented by an additional symbol scrambling, which is located in L1.5. Data scrambling is used to mitigate the effects of EMR/EMC by spreading the information transmission energy of the Link over a possibly large frequency band using a data randomization technique. Before being presented as PHY_SAP data symbols to the M-PHY, the L1.5 symbol scrambling process superposes L1.5 PHY data symbols with a pseudo-random bit sequence of a Pseudo-Random-Bit-Sequence generator. This superposition does not destroy information and can be reversed at the receiver side. Applying
this technique effectively avoids repetitive high frequency patterns on the Link and thus the emission of unduly high energy in a specific frequency band.

#### 4.6.3 M-PHY Data Rates

[MIPI02] defines two RATE series (A and B) of pre-determined frequencies that are used for high-speed data exchange. The RATE-A series provides three frequencies or Gears defined at 1.25 (HS-G1 or HS- GEAR1), 2.50 (HS-G2), 5.0 (HS-G3), and 10.0 (HS-G4) Gbps. Expressed as a bandwidth that is actually available to the next-higher protocol layer, this respectively results in 1.0, 2.0, 4.0, and 8.0 Gbps due to 8b10b encoding. Frequencies for the RATE-B series are about 17% higher than RATE-A series and are primarily provided for EMI/EMC reasons. UniPro gives the controlling Application the choice of which series to use per Link (same setting for both directions) and which Gear to use per Link direction. For Low-Speed mode (LS_MODE) data exchange, [MIPI02] also defines a series of Gears that give control of the trade-off between bandwidth and power. Thus, PWM-G1 support a range of raw bit-rates between 3 and 9 Mbps. This means that a TX may send at rates anywhere within this range, resulting in an effective bit- rate (due to 8b10 encoding) of 2.4 to 7.2 Mbps. For successive gears (PWM-G2 to PWM-G7), these speeds are multiplied by a factor of two for each higher Gear. Note that for practical reasons, UniPro does not support PWM-G0, but uses for lowest speed transmissions PWM-G1. The M-PHY’s high-speed bandwidth can be increased by utilizing up to four lanes per direction. Using four Data Lanes behaves like a single PHY Lane with a 4x higher bandwidth. The M-PHY PWM-MODE can also run over multiple Lanes. As UniPro does not mandate the same reference clocks for near end M-PHY and peer side M-PHY, the transmission data rates between sender and receiver may differ slightly. UniPro supports payload data rate reduction at the transmitter by inserting periodically skip symbols. Skip symbols are special M-PHY control symbols that are transmitted for the only purpose to consume Link bandwidth, they are skipped at the receiver without any functional interpretation. Thus, net payload data rate over the Link can be kept below a limit which can be handled by a receiver operating at the lowest possible reference clock frequency. A UniPro PA Layer implements skip symbol insertion at the PA-TX. A UniPro PA-RX architecture may opt to exploit skip symbol insertion from the peer PA-TX. Skip symbol insertion at the transmitter may be disabled according to requirements of the receiver. A peer UniPro PA-RX may be implemented in a way not requiring skip symbol insertion for the purpose of plesiochronous clock adaptation between local and peer. Even in this case, the peer receiver should be able to receive and discard inserted skip symbols. The peer PA-RX communicates the architectural need for skip symbol insertion to the local PA-TX during Link Startup capability exchange phase. Despite a peer PA-RX architecture requirement for skip symbol insertion, the local Application may overrule this request and disable PA-TX skip symbol insertion, if it has knowledge of relevant system clocking information. An example for such a case would be the use of a shared reference clock between local and peer or the knowledge of the Application that the local PA-TX always runs at lower symbol frequencies than the peer PA-RX receiver.

#### 4.6.4 M-PHY Power States

The two directions of an M-PHY Link have independent L1 power states. States supported by M-PHY transmitters and receivers can be found in [MIPI02]. The most relevant M-PHY states (and their mapping to Power State names used by UniPro) include the following:
- Unpowered (OFF_STATE); assumes the peer Device’s RX is not powered. The Link cannot get
out of this Power State on its own because the RX is unpowered.
- HIBERN8 (HIBERNATE_STATE); allows the Link to be put into low-power state for sustained
periods of inactivity. The Link can become active again via in-band means.
- PWM-BURST (SLOW_STATE); enables communication in the multi-Mbps range.
- STALL (SLEEP_STATE); for periods of inactivity when operating in FAST_STATE.
- HS-BURST (FAST_STATE); enables communication in the Gbps speed range.
- SLEEP (SLEEP_STATE); for periods of inactivity when operating in SLOW_STATE.
Note: The HIBERNATE_STATE receives special treatment within the UniPro stack compared to all the other Power States. The reasons why are mentioned in Section 4.8. Note: UniPro does not allow an Application to put any of the directions of a Link into SLEEP_STATE. SLEEP_STATE is supported by allowing a UniPro stack to autonomously toggle M-PHY between SLEEP_STATE and either FAST_STATE or SLOW_STATE. Thus, if one direction of the Link happens to be in SLEEP_STATE, and some data needs to be sent, the UniPro stack has the capability to go to FAST or SLOW state, thus enabling bidirectional communication. This approach also explains why UniPro can hide the distinction between M-PHY's STALL and SLEEP states from Applications. Controlling Power State transitions on M-PHY is quite complicated. Sometimes only a simple form of line- state signaling is enough. This could, for instance, involve asserting the lines to a negative differential state (DIF-N) for a longer period of time than can occur during normal operation. In such a case, the transmitter can signal a Power State transition and the attached receiver automatically recognizes the transition. Due to the limited options provided by line state signaling, various other transitions involve higher protocol layers. Rather than expose this complexity to the Application that controls the UniPro Link, the UniPro stack abstracts many PHY related details. M-PHY SLEEP and STALL states already require extremely low power consumption from the M-PHY as no data is transmitted. This contradicts with the requirement to be able to restart as quickly as possible the next burst of data transmission. UniPro helps local and peer M-PHY implementations to adjust their power consumption during STALL or SLEEP by a low level protocol signaling scheme at the end of a burst. When the burst ends on a single M-PHY control marker “End-of-Burst” (EoB), the UniPro protocol expects the following M-TX STALL or SLEEP to be of short duration. However, if the burst ends on a transmission of a pair of M-PHY EoB markers, the UniPro protocol expects a longer period of inactivity on the Link and grants an additional recovery time for the peer receiver to wake up from deeper power saving.

#### 4.6.5 L1 Idles

One of the tasks of the PHY Layer is to transmit special L1 Idle symbol sequences on the line when the M_PHY is in PWM_BURST or HS_BURST state and there is no data to send. These Idle symbols are thus inserted in the gaps between Packets and are removed by the corresponding L1 receiver's decoder. In the case of unscrambled data transmission over the M-PHY, Idle symbols map to pairs of special 10-bit M-PHY-defined FILLER control symbols. The use of pairs of PHY Idle symbols, when used with a UniPro stack, is convenient because it ensures that upper protocol layers can maintain 16-bit alignment on headers, trailers and payload. In the case of scrambled data transmission, an L1 Idle symbol sequence is transmitted as an even number of pseudo-randomly generated M-PHY data symbols marked by a leading MK3 marker symbol and a trailing M-PHY FILLER symbol.
