---
spec: UniPro
spec_version: "v1.8"
section: "6.6.9-6.6.11"
title: "6.6.9 AFCx Frame Transmission ... 6.6.11 Error Detection Mechanism"
parent_sections: ["6 Data Link Layer (L2)", "6.6 Protocol Features"]
pdf_pages: "198-200"
printed_pages: "176-178"
has_tables: false
figures: ["70", "71"]
---

# 6.6.9 AFCx Frame Transmission

All AFC Frame transmission rules shall be enabled only after the first AFCx Frame with the CReq bit set to ‘1’ is transmitted as a result of a DL_LM_LINKSTARTUP.req or DL_HIBERNATE_EXIT.req. In all other cases, AFC Frame transmission shall be disabled for TC1 after the initial AFC exchange if TC1 is not present in the peer Device, which is the case when DL_PeerTC1Present is FALSE. The following rules shall be used to trigger the transmission of AFCx Frames with the CReq bit set to ‘0’:
- After reception of a NAC Frame
- Before transmitting a NAC Frame, if that NAC Frame is not triggered by
FCx_PROTECTION_TIMER or TCx_REPLAY_TIMER expiry. L2 shall be able to receive AFC Frames before a NAC Frame. The cases dealing with timer expiry are explained in Section 6.6.7 and Section 6.6.8.2.
- After TCx_REPLAY_TIMER has expired
- After AFCx_REQUEST_TIMER has expired. In this case, the AFCx Frame’s priority shall be
promoted.
- When the difference between the current received Frame Sequence Number that needs to be
acknowledged (currentTCxFrSeqNum) and the last acknowledged Frame Sequence Number (lastAFCxFrSeqNum) exceeds the DL_TCxOutAckThreshold threshold: Equation 2: [(32 + currentTCxFrSeqNum – lastAFCxFrSeqNum) mod 32] > DL_TCxOutAckThreshold
- After reception of a retransmitted Data Frame, when the Frame Sequence Number of that frame
equals the last acknowledged Frame Sequence Number. See Line 4291.
- When the difference between the available credits (the A credit accumulator) and the sent credits
(the S credit register) exceeds the DL_AFCxCreditThreshold threshold (see Section 6.6.7): Equation 3: [(2DL_CreditValSizeBits + A – S) mod 2DL_CreditValSizeBits] > DL_AFCxCreditThreshold
- After reception of an AFCx Frame with the CReq bit set to ’1’. The response to this case shall be
transmission of AFCx with priority promoted, even when DL_PeerTCxPresent is FALSE.
- After reception of PA_DL_PAUSE.ind while the AFCx_REQUEST_TIMER is running. The
response to this case shall be transmission of AFCx with priority promoted. The following rules shall be used to trigger transmission of AFCx Frames with CReq bit set to ‘1’:
- After FCx_PROTECTION_TIMER has expired. The response to this case shall be transmission of
AFCx with priority promoted.
- For first AFC sent during initial AFC exchange (see Section 6.7)

#### 6.6.10 NAC Frame Transmission

Prior the transmission of a NAC Frame, the primitive PA_LANE_ALIGN.req shall be triggered. A NAC Frame (may have RReq bit set to ’1’) shall be transmitted when at least one of the following conditions occurs:
- A CRC error in an incoming Frame
- A RX buffer overflow of any TC
- Reception of a Frame with a payload length more than DL_SYMBOL_MTU symbols in any TC
- An incorrect Frame Sequence Number in the received Data Frame for any TC (see following
description)
- An AFCx symbol not followed by two data symbols
- A NAC symbol not followed by one data symbol
- An EOF_EVEN or EOF_ODD symbol not followed by a data symbol, i.e. CRC symbol
- Reception of a PA_ERROR.ind
- Reception of a COF, EOF_EVEN or EOF_ODD symbol when a Frame has not been started
- Reception of a SOF symbol when a Data Frame of the same Traffic Class is already ongoing and
the Data Frame is not currently preempted
- Reception of a SOF symbol with TC=0 when a TC1 Data Frame is already ongoing
- Reception of a COF symbol during a Data Frame of the same Traffic Class, when that Data Frame
has not been preempted
- Reception of a COF symbol continuing a Data Frame of a different TC
- Reception of an EOF_EVEN, EOF_ODD, or a data symbol after the CRC of a preempting Frame
- Reception of a DL control symbol with invalid values for defined fields, e.g. undefined Control
Symbol Type or TC
- Reception of an unexpected framing sequence; data symbols received between Frames
When any of the above errors are detected at the receiver, any partially received Data Frame shall be discarded. After transmitting a NAC Frame, NAC transmission shall be disabled until the DL Layer receives one Data or Control (AFC or NAC) Frame without any error, e.g. CRC error, wrong Frame Sequence Number, etc., and in the case of Data or AFC, they can be of any TC. NAC Frame transmission shall be disabled immediately after scheduling a NAC as a response to any of the above errors. I.e., even if after scheduling a NAC, the DL Layer has not yet received the corresponding Service Primitives PA_ESCDATA.cnf_L() and PA_DATA.cnf_L() from the PA Layer, NAC transmission shall be disabled until the DL Layer detects an event that re-enables NAC transmission. Although NAC Frame transmission may be disabled, a NAC Frame shall be transmitted with the RReq bit set according to parameter PAReverseLinkInitialized of the previously received PA_INIT.cnf_L, when at least one of the following conditions occurs:
- The FCx_PROTECTION_TIMER expires while waiting to receive an AFCx Frame in response to
a previously sent AFCx Frame with CReq bit set to ‘1’.
- The TCx_REPLAY_TIMER expires.
In this context, an incorrect Frame Sequence Number in a received Data Frame for any TC means a Sequence Number that appears to be from a future Frame. If the expected Frame Sequence Number is ExpSeq and the received Frame Sequence Number is RcvSeq, RcvSeq is incorrect if the following equation is satisfied: Equation 4: 0 < (32 + RcvSeq – ExpSeq) mod 32 < 16 A Data Frame is considered preempted when at least one Frame has preempted it and no COF symbol for the same Traffic Class has been received yet to resume that Frame. Examples of symbol sequences when this NAC generation condition holds are (SOF symbol with TC=0, DATA, SOF symbol with TC=0), when no preemption has occurred for the started Frame, or (SOF symbol with TC=0, DATA, AFC symbol, DATA, DATA, COF symbol with TC=0, DATA, SOF symbol with TC=0), when an earlier preemption has completed and the ongoing TC0 Data Frame is no longer preempted. A SOF symbol during an ongoing Frame of the same TC is permitted when a replay starts, but only when the Frame is preempted, as a replay always generates an AFC Frame before any replayed Data Frame. For example, the symbol sequence (SOF symbol with TC=0, DATA, AFC symbol, DATA, DATA, SOF symbol with TC=0) is valid and does not generate a NAC Frame, since the second SOF symbol with TC=0 represents the beginning of a replayed Data Frame.

#### 6.6.11 Error Detection Mechanism

The Data Link Layer shall detect transmission errors using CCITT CRC-16 [ITUT03] for all Data Frames and Control Frames (AFC and NAC). The CRC shall cover all symbols, including any COF symbols, from the first control symbol of the Frame (SOF, AFC or NAC symbol) up to, but not including, the CRC symbol of the Frame, as shown in Figure 70. Also, bit 16 of the DL Layer data symbol that carries the CRC checksum, which is always set to zero, shall not be covered by CRC.

![Figure 70 — CRC Coverage](images/fig-70.png)

**Figure 70 — CRC Coverage**

The CRC-16 has the following polynomial: G(x) = x16 + x12 + x5 + 1 To calculate the CRC-16 at the transmitter, the CRC-16 value shall be initialized to 0b1111 1111 1111 1111 (D[15], D[14], … D[1], D[0]). In addition, the first bit of the CRC-16 calculation shall be the most significant bit (bit 16) of the DL symbol. Finally, the calculation bit sequence shall be complemented to obtain the CRC- 16 checksum. A DL Layer data symbol (bit 16 = 0) shall carry the 16-bit CRC value with X15 through X0 of the CRC-16

![Figure 71 — Bit Allocation for CRC-16 Checksum in DL Layer Data Symbol](images/fig-71.png)

**Figure 71 — Bit Allocation for CRC-16 Checksum in DL Layer Data Symbol**

At the receiver, the initial value of the CRC-16 calculation shall be 0b1111 1111 1111 1111 (D[15], D[14], … D[1], D[0]). If a Frame payload (including DL Layer control symbols and DL Layer data symbols) are sent to the CRC-16 calculator at the receiver, it shall result, in the absence of transmission errors, in the same checksum that has been received. An example illustration of CRC calculation is given in Annex B.3.
