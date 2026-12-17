---
spec: M-PHY
spec_version: "v5.0"
section: "6.1-6.3"
title: "6.1 Line Characteristics ... 6.3 Methodology Guidance for Validating a LANE"
parent_sections: ["6 Electrical Interconnect (Informative)"]
pdf_pages: "135-136"
printed_pages: "115-116"
has_tables: true
figures: []
---

# 6.1 Line Characteristics

The LINE delay, TLINE, is defined as the time during which a signal is transmitted from the M-TX to M-RX through the LINE. The TLINE parameters and test conditions are summarized in Table 25.


**Table 25 — Interconnect Parameters**
| Parameter | Symbol | Values |  | Unit | Note / Test Condition |
|---|---|---|---|---|---|
|  |  | Min. | Max. |  |  |
| LINE delay | TLINE | – | 7 | ns | Measured between zero crossings at test points1 with conformance test signal source2 and pattern3 |

Note: 1. Measured between LINE input port and LINE output port, which is terminated by a reference resistor, RREF, and reference capacitors, CPIN_RX, at both pins. 2. External signal source connected to LINE input port. 3. Test pattern CJTPAT at maximum data rate.

### 6.2 Methodology

The method described here imports a LANE's S-parameters into a simulation environment that includes worst case models for M-TX and M-RX as well as stress patterns. The resulting time domain simulation, from which voltage and timing can be obtained, is compared against those defined for the M-RX in Section 5. The interconnect characteristics are completely defined by its mixed-mode S-parameter models., i.e. insertion loss, return loss, and coupling effects. These parameters are sufficient to completely characterize all interconnect-induced parasitic effects including impedance mismatch and discontinuities, insertion loss, crosstalk, jitter amplification, jitter attenuation and insertion. A long interconnect tends to be dominated by insertion loss and crosstalk, while a short interconnect tends to be dominated by impedance discontinuities. Since both types of LINE are possible, it is necessary to provide a means of characterizing the interconnect that comprehends all possible LANE characteristics. It is also necessary to take into account the LANE's S-parameters with a worst case M-TX behavioral model and stress patterns, e.g. CJTPAT. The time domain results can be compared against the parameters defined in Section 5.

### 6.3 Methodology Guidance for Validating a LANE

An interconnect can be characterized using the following methodology:
- 
Extract S-parameters (insertion loss, return loss and, if applicable, coupling) for the interconnect under test.
- 
Import S-parameters into an interface simulation environment based on M-TX and M-RX models.
- 
Tune the models to produce electrical characteristics as defined in Section 5.
- 
Worst case M-TX model feeds stressed test patterns, e.g. CJTPAT, into interconnect S-parameters model and then into M-RX model.
- 
Compare simulation results to specifications that should be respected at the input of the M-RX.
