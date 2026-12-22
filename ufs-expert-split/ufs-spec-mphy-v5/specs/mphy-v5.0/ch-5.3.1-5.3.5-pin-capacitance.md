---
spec: M-PHY
spec_version: "v5.0"
section: "5.3.1-5.3.5"
title: "5.3.1 PIN Capacitance ... 5.3.5 PIN Parameters"
parent_sections: ["5 Electrical Characteristics", "5.3 PIN Characteristics"]
pdf_pages: "133-135"
printed_pages: "113-115"
has_tables: true
figures: []
---

# 5.3.1 PIN Capacitance

The single-ended PIN capacitance CPIN_RX of the M-RX is defined as the capacitance between the RXDP and RXDN PINs to ground. CPIN_RX is the lump sum of all single-ended capacitance at an M-RX PIN. The single-ended PIN capacitance should conform to the limit of CPIN_RX. The PIN capacitance mismatch ∆CPIN_RX of an M-RX is defined as the difference of the PIN capacitances at RXDP and RXDN. The PIN capacitance mismatch shall conform to the limits of ∆CPIN_RX. ∆CPIN_RX limits the timing skew between the single-ended signals.

#### 5.3.2 PIN Signal Voltage Range

The PIN signal voltage VPIN is defined as the single-ended signal voltage of an M-RX or M-TX PIN to ground. No structure within an M-RX or M-TX shall be damaged when a DC voltage that is within the limits of VPIN is applied at a PIN for an indefinite period of time. The single-ended output signals of an M-TX shall conform with the limits of VPIN.

#### 5.3.3 PIN Leakage Current

The PIN leakage current, ILEAK, is defined as the PIN current flowing in, or out, of a MODULE when a single-ended voltage in the PIN signal voltage range, VPIN, is applied at a MODULE PIN while the differential voltage at the MODULE PINs is in the squelch common-mode voltage range, VCM_SQ. ILEAK is defined for a MODULE that does not drive the LINE and, in the case of an M-RX, with its termination resistor disabled. The PIN leakage current of a MODULE PIN shall conform with the limits of ILEAK. The PIN leakage current mismatch ∆ILEAK_TX is defined as the difference of the PIN leakage currents at the TXDP and TXDN PINs of an M-TX, when signal voltages are applied which conform with the VCM_SQ and VDIF_SQ ranges. The PIN leakage current mismatch shall stay in the limits of ∆ILEAK_TX.

#### 5.3.4 Ground Shift

The ground shift VGNDSH is defined as the ground potential difference of an M-TX and M-RX within a LANE. The ground shift of MODULEs within a LANE shall conform with the limits of VGNDSH. The ground shift is taken into account in the definition of signal voltage parameters. It does not need to be added on top of any signal parameter.

#### 5.3.5 PIN Parameters

The common PIN characteristics of an M-RX and M-TX are summarized in Table 24.


**Table 24 — PIN Parameters**
| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| CPIN_RX | – | 1.5 | pF | PIN capacitance. Recommended PIN capacitance to ground at an M-RX PIN1. |
| ∆CPIN_RX | -0.15 | 0.15 | pF | Mismatch of PIN capacitance. Mismatch of M-RX PIN capacitances2. |
| VPIN | -100 | 600 | mV | PIN signal voltage range. Signal voltage range. |
| ILEAK | -10 | 10 | µA | PIN leakage current. |
| ∆ILEAK_TX | -5 | 5 | µA | M-TX PIN leakage current mismatch. |
| VGNDSH | -50 | 50 | mV | Ground shift. Ground shift between M-TX and M-RX. |

Note: 1. Includes package capacitance. 2. For recommended PIN capacitance only.
