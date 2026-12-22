---
spec: M-PHY
spec_version: "v5.0"
section: "4.7.2"
title: "4.7.2 BURST States"
parent_sections: ["4 Architecture and Operation", "4.7 FSM State Descriptions"]
pdf_pages: "53-64"
printed_pages: "33-44"
has_tables: true
figures: ["13", "14", "15"]
---

# 4.7.2 BURST States

Data transmission occurs in BURSTs with power saving states between BURSTs. BURSTs can be transferred in HS-MODE or LS-MODE, HS-BURST in HS-MODE, and LS-BURST in LS-MODE. There are two variants of LS-BURSTs depending on the applied signaling scheme, PWM-BURST for a Type-I MODULE, and SYS-BURST for a Type-II MODULE. This section specifies the sequence of events during BURST states.
- 
The Min_SAVE_Config_Time_Capability attribute includes all implementation specific timings required to prepare for the reception of the next BURST after configuration during SAVE.
- 
The RX_Min_SAVE_Config_Time_Capability attribute (or alternatively the RX_Extended_Min_SAVE_Config_Time_Capability attribute) defines the time TRX_MIN_SAVE_CONFIG. This time includes all implementation specific timings required to prepare for the reception of the next BURST after configuration during SAVE.
- 
The attribute RX_Extended_Min_SAVE_Config_Time_Capability is optional, but should be implemented. If supported, then it takes precedence over RX_Min_SAVE_Config_Time_Capability; and RX_Min_SAVE_Config_Time_Capability shall be set to its maximum value defined in Table 42. Irrespective of the Capability in use, the time TRX_MIN_SAVE_CONFIG shall not exceed its maximum value defined in Table 6.
- 
The TX_Min_SAVE_Config_Time_Capability attribute (or alternatively the TX_Extended_Min_SAVE_Config_Time_Capability attribute) defines the time TTX_MIN_SAVE_CONFIG. This time shall not exceed its maximum value defined in Table 6. It includes all implementation specific timings required to prepare for the transmission of the next BURST after configuration during SAVE.
- 
The attribute TX_Extended_Min_SAVE_Config_Time_Capability is optional, but should be implemented. If supported, then it takes precedence over TX_Min_SAVE_Config_Time_Capability; and TX_Min_SAVE_Config_Time_Capability shall be set to its maximum value defined in Table 39. After configuration, the protocol layer shall wait at least for the time TMIN_SAVE_CONFIG before starting the BURST. Parameters


**Table 6 — TRX_MIN_SAVE_CONFIG, TTX_MIN_SAVE_CONFIG, and TMIN_SAVE_CONFIG Capabilities and**
| Attribute or Parameter | Value | Allowed Maximum Units |  |
|---|---|---|---|
| TRX_MIN_SAVE_CONFIG | IF (RX_Extended_Min_SAVE_Config_Time_Granularity_Capability = 1) TRX_MIN_SAVE_CONFIG = RX_Extended_Min_SAVE_Config_Time_Capability ELSE TRX_MIN_SAVE_CONFIG = RX_Min_SAVE_Config_Time_Capability * 0.04 END | 10 µS | µS |
| TTX_MIN_SAVE_CONFIG | IF (TX_Extended_Min_SAVE_Config_Time_Granularity_Capability = 1) TTX_MIN_SAVE_CONFIG = TX_Extended_Min_SAVE_Config_Time_Capability ELSE TTX_MIN_SAVE_CONFIG = TX_Min_SAVE_Config_Time_Capability * 0.04 END | 100 µS | µS |
| TMIN_SAVE_CONFIG | IF (remote TRX_MIN_SAVE_CONFIG is known) TMIN_SAVE_CONFIG = MAX (local TTX_MIN_SAVE_CONFIG, remote TRX_MIN_SAVE_CONFIG) ELSE TMIN_SAVE_CONFIG = 100 END | 100 µS | µS |

Each BURST starts from the SAVE state for that operating mode, with a transition from DIF-N to DIF-P. After a period of DIF-P called PREPARE, a sequence of 8b10b encoded symbols follows as specified in Section 4.7.2.1. After the last 8b10b SYMBOL of the BURST either a series of b0s or a series of b1s (TAIL-OF-BURST) is transmitted. A series of equal bits violate 8b10b code characteristics, and indicates whether the M-RX returns to the SAVE state of the current operating mode. In the case of PWM signaling, the last bit of the sequence is inverted to indicate the end of LINE activity.
Each BURST state contains a sub-state machine that specifies the sequence of events during a BURST, which is shown in Figure 13. There is much similarity between individual BURST states, but there are also distinct differences due to the exploited signaling schemes, which are explained in the following sections. The following sections specify the details of the BURST sub-state machine.
SAVE state: PREPARE SYNC First MARKER0 for PAYLOAD symbols: TAIL-OF-BURST STALL or SLEEP LINE state: DIF-P; Any 8b10b data symbols with symbol synchronization, DATA & MK0, MKn; Function: Run length LINE state: DIF-N; Function: request for BURST 7/10 edge density. RD initialization, FLR for Idling if no violation indicating a Unconstrained length Function: clock/bit and start of PAYLOAD TX data available change of state synchronization Duration: 0 to 15 SI or 24+P SI By default extended until MK0

![Figure 13 — BURST SAVE: Detailed Sub FSM](images/fig-13.png)

**Figure 13 — BURST SAVE: Detailed Sub FSM**


##### 4.7.2.1 PREPARE for BURST

PREPARE is the initial sub-state of BURST which allows settling of LINE levels and transceiver settings before the bitstream is started. LINE state during PREPARE is DIF-P. If an M-RX is configured to terminate the LINE during the BURST, the termination shall be enabled during PREPARE. Signal integrity shall be maintained during any change of termination status. At the end of PREPARE, the LINE signals shall be settled. The length of PREPARE is configurable and specified in Table 8. The length of PREPARE in the local M-TX shall be greater than, or equal to the corresponding value of the remote M-RX parameters in the appropriate MODE, i.e., THS_PREPARE in HS-MODE, TPWM_PREPARE in PWM-MODE and TSYS_PREPARE in SYS-MODE. TPWM_PREPARE of the local M-TX shall not exceed the minimum value of TLINE-RESET-DETECT-LS. The PREPARE capabilities of the remote M-RX are used to configure the PREPARE duration of the local M-TX using the following equation: M-TX LS_PREPARE_LENGTH >= RX_LS_PREPARE_LENGTH_capability

##### 4.7.2.2 SYNC

For HS-MODE, the PREPARE sub-state period shall be followed by a SYNC sequence. The SYNC sequence is intended for bit synchronization of the M-RX to the embedded clock data stream. The SYNC sequence shall be a serialized subset of 8b10b data symbols with a high edge density for fast synchronization. Therefore, only symbols with at least seven transitions inside the symbol (out of nine possible transitions) shall be used for the SYNC sequence. Data symbols fulfilling this condition are listed in Table 7. The SYNC sequence shall, by default, be generated by M-TX (TX_SYNC_Source = INTERNAL_SYNC), but can be optionally configured to be provided by the protocol (TX_SYNC_Source = EXTERNAL_SYNC). The default SYNC sequence shall be an alternating D10.5 and D26.5 pattern that may start with either of the two symbols. A SYNC pattern provided by the protocol shall only contain data symbols listed in Table 7. The SYNC sequence may start with RD of +1 or -1. However, for DC-balance, the SYNC sequence shall be encoded according to Running Disparity rules.


**Table 7 — Valid Data Symbols for SYNC Sequence**
| Symbol Name | HGFEDCBA | RD = +1 | RD = -1 | Number of Transitions |
|---|---|---|---|---|
|  |  | abcdeifghj | abcdeifghj |  |
| D10.2 | 01001010 | 0101010101 | 0101010101 | 9 |
| D21.5 | 10110101 | 1010101010 | 1010101010 | 9 |
| D2.2 | 01000010 | 0100100101 | 1011010101 | 8 |
| D4.2 | 01000100 | 0010100101 | 1101010101 | 8 |
| D21.0 | 00010101 | 1010100100 | 1010101011 | 8 |
| D21.4 | 10010101 | 1010100010 | 1010101101 | 8 |
| D31.2 | 01011111 | 0101000101 | 1010110101 | 8 |
| D5.2 | 01000101 | 1010010101 | 1010010101 | 8 |
| D9.2 | 01001001 | 1001010101 | 1001010101 | 8 |
| D10.5 | 10101010 | 0101011010 | 0101011010 | 8 |
| D10.6 | 11001010 | 0101010110 | 0101010110 | 8 |
| D21.1 | 00110101 | 1010101001 | 1010101001 | 8 |
| D21.2 | 01010101 | 1010100101 | 1010100101 | 8 |
| D22.5 | 10110110 | 0110101010 | 0110101010 | 8 |
| D26.5 | 10111010 | 0101101010 | 0101101010 | 8 |
| D1.2 | 01000001 | 1000100101 | 0111010101 | 7 |
| D2.5 | 10100010 | 0100101010 | 1011011010 | 7 |
| D2.6 | 11000010 | 0100100110 | 1011010110 | 7 |
| D4.5 | 10100100 | 0010101010 | 1101011010 | 7 |
| D4.6 | 11000100 | 0010100110 | 1101010110 | 7 |
| D10.0 | 00001010 | 0101010100 | 0101011011 | 7 |
| D10.4 | 10001010 | 0101010010 | 0101011101 | 7 |
| D15.2 | 01001111 | 1010000101 | 0101110101 | 7 |
| D16.2 | 01010000 | 1001000101 | 0110110101 | 7 |
| D21.7 | 11110101 | 1010100001 | 1010101110 | 7 |
| D22.0 | 00010110 | 0110100100 | 0110101011 | 7 |
| D22.4 | 10010110 | 0110100010 | 0110101101 | 7 |
| D23.5 | 10110111 | 0001011010 | 1110101010 | 7 |
| D26.0 | 00011010 | 0101100100 | 0101101011 | 7 |
| D26.4 | 10011010 | 0101100010 | 0101101101 | 7 |
| D27.5 | 10111011 | 0010011010 | 1101101010 | 7 |
| D29.5 | 10111101 | 0100011010 | 1011101010 | 7 |
| D31.5 | 10111111 | 0101001010 | 1010111010 | 7 |
| D31.6 | 11011111 | 0101000110 | 1010110110 | 7 |


| Symbol Name | HGFEDCBA | RD = +1 | RD = -1 | Number of Transitions |
|---|---|---|---|---|
|  |  | abcdeifghj | abcdeifghj |  |
| D2.0 | 00000010 | 0100101011 | 1011010100 | 7 |
| D2.4 | 10000010 | 0100101101 | 1011010010 | 7 |
| D4.0 | 00000100 | 0010101011 | 1101010100 | 7 |
| D4.4 | 10000100 | 0010101101 | 1101010010 | 7 |
| D5.5 | 10100101 | 1010011010 | 1010011010 | 7 |
| D5.6 | 11000101 | 1010010110 | 1010010110 | 7 |
| D6.2 | 01000110 | 0110010101 | 0110010101 | 7 |
| D9.5 | 10101001 | 1001011010 | 1001011010 | 7 |
| D9.6 | 11001001 | 1001010110 | 1001010110 | 7 |
| D10.1 | 00101010 | 0101011001 | 0101011001 | 7 |
| D11.5 | 10101011 | 1101001010 | 1101001010 | 7 |
| D12.2 | 01001100 | 0011010101 | 0011010101 | 7 |
| D13.5 | 10101101 | 1011001010 | 1011001010 | 7 |
| D18.2 | 01010010 | 0100110101 | 0100110101 | 7 |
| D19.5 | 10110011 | 1100101010 | 1100101010 | 7 |
| D20.2 | 01010100 | 0010110101 | 0010110101 | 7 |
| D21.3 | 01110101 | 1010100011 | 1010101100 | 7 |
| D21.6 | 11010101 | 1010100110 | 1010100110 | 7 |
| D22.1 | 00110110 | 0110101001 | 0110101001 | 7 |
| D22.2 | 01010110 | 0110100101 | 0110100101 | 7 |
| D25.5 | 10111001 | 1001101010 | 1001101010 | 7 |
| D26.1 | 00111010 | 0101101001 | 0101101001 | 7 |
| D26.2 | 01011010 | 0101100101 | 0101100101 | 7 |
| D31.0 | 00011111 | 0101001011 | 1010110100 | 7 |
| D31.4 | 10011111 | 0101001101 | 1010110010 | 7 |

The SYNC sequence has a minimum duration, TSYNC, that is configurable in order to accommodate different application conditions as shown in Table 8. The TSYNC attributes of the remote M-RX are added to configure the SYNC duration of the local M-TX using the following equation: M-TX SYNC_range = M-RX SYNC_range M-TX SYNC_length = M-RX SYNC_length


**Table 8 — PREPARE, SYNC, and ADAPT Attribute and Dependent Parameter Values**
| Attribute or Parameter | Value | Unit s |
|---|---|---|
| HS_PREPARE_LENGTH 0 to 15 |  | n/a |
| THS_PREPARE | HS_PREPARE_LENGTH*2(GEAR – 1) | SI |
| LS_PREPARE_LENGTH 0 to 10 |  | n/a |
| TPWM_PREPARE | TPWM_PREPARE_calc = MAX(2(M-TX LS_PREPARE_LENGTH – 6),1) TPWM_PREPARE = MIN(TPWM_PREPARE_calc, MIN(TLINE-RESET-DETECT-LS)) | SI |
| TSYS_PREPARE | LS_PREPARE_LENGTH | SI |
| SYNC_length | 0 to 15 | n/a |
| SYNC_range | 0 to 1 | n/a |
| TSYNC | IF (SYNC_range = FINE) TSYNC = SYNC_length ELSE (IF SYNC_range = COARSE) IF(M-RX) TSYNC = MIN(2SYNC_length, 214) ELSE TSYNC = 2SYNC_length END END | SI |
| ADAPT_length | 0 to 127 | n/a |
| ADAPT_range | 0 to 1 | n/a |
| TADAPT | IF (ADAPT_range = FINE) TADAPT = 650 * (ADAPT_length + 1) ELSE (IF ADAPT_range = COARSE) TADAPT = 650 * 2ADAPT_length, where ADAPT_length < 18 END | bit |

In HS-BURST the SYNC sequence is followed by PAYLOAD that shall start with a MARKER0 (MK0). The Protocol Layer can request transmission of MARKER0 if 8b10b encoding is enabled. If transmission of MARKER0 is not requested before the configured SYNC length expires, and 8b10b encoding is enabled, the SYNC sequence shall be extended until the Protocol Layer requests transmission of MARKER0. SYS-BURST, and PWM-BURST do not include SYNC.

##### 4.7.2.3 ADAPT

If an M-RX supports ADAPT, the PREPARE sub-state may be followed by the ADAPT sub-state for HS-G4 and HS-G5. The ADAPT sub-state is intended for the M-RX equalizer training to adapt to the channel characteristic, when receiving an HS data stream. The ADAPT state is executed individually and independently per HS-G4 and/or HS-G5 upon the initial HS-BURST entry for that HS-GEAR. The ADAPT sequence shall start with an MK0 followed by an 8b10b encoded PRBS9 pattern completed by one b0 bit. Adding this bit enables complete encoding of the ADAPT sequence. The PRBS9 pattern is generated in the M-TX by a linear feedback shift register with feedback on the 5th and 9th taps as described by [ITUT01]. The 8b10b encoded ADAPT sequence repeats every 650 bits. The ADAPT sub-state ends with the transmission of a TAIL-OF-BURST, upon which the M-RX and M-TX shall return to the STALL state. The ADAPT sequence shall be generated by M-TX, and cannot be provided by the protocol. The ADAPT sequence has a duration, TADAPT, that is configurable to accommodate different application conditions, as shown in Table 8. The ADAPT duration of an M-TX TADAPT is set according to the remote M-RX capabilities RX_HS_Gx_ADAPT_INITIAL_Capability and RX_HS_Gx_ADAPT_REFRESH_Capability. These capabilities describe the length for an Initial ADAPT after power-up and for a shorter Refresh ADAPT sequence during LINK operation, respectively. An M-RX shall store the equalizer settings in HIBERN8 and during LINE-RESET. A protocol can initiate ADAPT upon HIBERN8 exit or after LINE-RESET. An M-RX shall complete its training in the ADAPT sub-state within an ADAPT duration of TADAPT signaled from the M-TX. An M-RX shall be able to detect the TOB at the end of ADAPT, but shall not interpret any part of the ADAPT sequence as TOB. The protocol shall set TADAPT of an M-TX to fulfil the remote M-RX requirements. A protocol should be able to set TADAPT of an M-TX also to larger values. The beginning of the M-TX and remote M-RX ADAPT sub-states can be misaligned. The M-TX and remote M-RX FSMs are aligned at STALL entry through TOB detection. The ADAPT sub-state ends by returning to the STALL state. The remote M-RX can track RD but it shall not propagate errors during ADAPT. MODULEs can use TADAPT timers to time the end of ADAPT. When exiting the ADAPT sub-state to the STALL state, the TOB may be followed by an RCT. Note: A configuration change affecting the signaling may need to be followed by another ADAPT sequence. Figure 14 shows an example of an ADAPT operation. The duration of TADAPT is defined to start from the first MK0 up to the beginning of the TOB.

|  | DIF-P LINE at M-TX PINs |  | TADAPT |  | TLINE is the flight time through the interconnect |  |  |
|---|---|---|---|---|---|---|---|
|  |  |  | M M M PRBS9 sequence PRBS9 sequence |  |  |  |  |
| DIF-N TX-FSM STALL |  |  | K K K + b0 bit + b0 bit 0 0 0 ADAPT |  | TOB STALL |  | DIF-N |
|  |  |  |  |  |  |  |  |
| HS-PREPARE TLINE TLINE TLINE TLINE TLINE DIF-P LINE at M-RX PINs TOB |  |  |  |  |  |  |  |
| DIF-N |  | HS-PREPARE |  | ADAPT |  | DIF-N STALL |  |
| STALL |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |


![Figure 14 — ADAPT Operation](images/fig-14.png)

**Figure 14 — ADAPT Operation**

During initial discovery, the local protocol requests and reads capabilities of MODULEs on both sides of the LINK. If HS-G4 and HS-G5 equalizer capability is detected on both sides, the protocol transfers remote M-RX ADAPT length capability into local M-TX ADAPT length configuration. The local protocol shall configure the following setting for an Initial ADAPT:
- 
TX_HS_ADAPT_Length ≥ RX_HS_Gx_ADAPT_INITIAL_Capability The local protocol shall configure the following setting for a Refresh ADAPT:
- 
TX_HS_ADAPT_Length ≥ RX_HS_Gx_ADAPT_REFRESH_Capability When a HS-G4 or HS-G5 BURST is initiated (through MLANE-AdaptStart.request) and ADAPT has been configured (through RX_ADAPT_Control), the M-TX transitions from PREPARE to the ADAPT sub-state instead of SYNC. The M-TX transitions from DIF-P to transmitting the ADAPT sequence. Both M-TX and M-RX remain in the ADAPT sub-state for the equalizer training for a duration of TADAPT, as configured in the local ADAPT length configuration (see Table 8). The M-RX signals exit from the ADAPT sub-state by flipping the ADAPT_Control field of RX_ADAPT_Control from ADAPT to SYNC and returning to STALL. The M-TX ADAPT length TADAPT can be calculated according to Table 8 for configured TX_HS_ADAPT_LENGTH. The protocol can initiate subsequent retrainings through an M-LANE-AdaptStart.request service primitive, synchronously staging an RCT at both ends of the LINK, reconfiguring TADAPT at the M-TX, and writing the ADAPT_control field of RX_ADAPT_Control from SYNC to ADAPT and setting the ADAPT_type field of RX_ADAPT_Control to either INITIAL or REFRESH. During the execution of ADAPT, starting from M-LANE-AdaptStart to M-LANE-AdaptComplete, the protocol shall not issue an M-LANE-PREPARE.request.

##### 4.7.2.4 PAYLOAD of BURST

After SYNC or PREPARE period, PAYLOAD shall be transferred on request of the protocol. PAYLOAD starts with a MARKER0 and ends with the symbol before a TAIL-OF-BURST. Between the HEAD and TAIL symbols, any number of DATA0 to DATA255 or MARKER symbols can be transported in any order under protocol control via the PIF. Note that the MARKER0 symbol has comma properties. This shall be utilized in the M-RX, to acquire, check and regain symbol alignment on any occurrence of MARKER0. If during a BURST at any time after the first MARKER0 the protocol does not provide the next symbol request on time, the M-TX will insert FILLER symbols (FLR) in order to prevent failure and corruption of the serial stream. The protocol layer may periodically provide MARKER0 for the purposes of self-healing or re-synchronization. For EMI reasons, protocols are strongly encouraged to limit consecutive repetitions of FILLER or any symbol.

##### 4.7.2.5 Closure of BURST

With the transmission of TAIL-OF-BURST, the BURST ends and the M-RX and M-TX shall return to the appropriate SAVE state; this constant bit sequence violates the 8b10b coding rules. The M-RX shall exit BURST mode on detection of the constant bit sequence.

###### 4.7.2.5.1 Closure and Return to SAVE

If the BURST closure condition for exit to SAVE state is transmitted (see Table 9), the M-RX shall become unterminated. The termination shall be disabled and the LINE state settled within the time defined by either RX_Min_STALL_NoConfig_Time_Capability (exit to STALL) or RX_Min_SLEEP_NoConfig_Time_Capability (exit to SLEEP). As shown in Table 9, the number and format of bits differ for different BURST states depending on the signaling scheme. In the table, N is an integer number of symbols represented by TX_PWM_BURST_Closure_Extension of the local M-TX, and shall be greater than, or equal to, the value of RX_PWM_Burst_Closure_Length_Capability of the remote M-RX.


**Table 9 — Summary of BURST Closure Conditions (TAIL-OF-BURST)**
| MODE | MODULE | Return to SAVE |  |
|---|---|---|---|
|  |  | LINE Condition | State |
| HS | M-TX | DIF-N for 20 UIHS | STALL |
| HS | M-RX | DIF-N for 9 to 20 UIHS | STALL |
| PWM | M-TX | (9 + 10*N) PWM-b0 + PWM-b1 | SLEEP |
| PWM | M-RX | (≥ 9 PWM-b0) + PWM-b1 | SLEEP |
| SYS | M-TX | DIF-N for ≥ 10 UISYS | SLEEP |
| SYS | M-RX | DIF-N for 10 UISYS | SLEEP |


##### 4.7.2.6 Example of an HS-BURST

A time domain illustration of HS-BURST operation is shown in Figure 15. In this example the M-RX is (default) configured to provide LINE termination during HS-BURST, which can be noticed by the signal level changes during PREPARE and (exit-to-)STALL.

| BURST Loop | Configured PREPARE Period DIF-P LINE at M-TX PINs |  | Configured SYNC Length SYNC |  | PAYLOAD M K Data, MKn | TLINE is the flight time through the interconnect |  |  |
|---|---|---|---|---|---|---|---|---|
| DIF-N STALL | HS-PREPARE |  | 0 8b10b SYMBOLs |  |  | DIF-N STALL |  |  |
| BURST Loop | TLINE TTERM_ON_HS_RX TLINE DIF-P LINE at M-RX PINs |  | TLINE M SYNC K Data, MKn |  |  | TLINE TTERM_OFF_HS_RX TLINE |  |  |
|  |  |  |  |  |  |  |  |  |
| DIF-N |  | HS-PREPARE |  | 0 8b10b SYMBOLs |  |  | Exit to STALL | DIF-N STALL |
| STALL |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |


![Figure 15 — HS BURST Operation](images/fig-15.png)

**Figure 15 — HS BURST Operation**

43
