---
spec: M-PHY
spec_version: "v5.0"
section: "C.1"
title: "C.1 Dither Method"
parent_sections: ["Annex C SI Dithering (informative)"]
pdf_pages: "223-224"
printed_pages: "203-204"
has_tables: true
figures: ["66"]
---

# C.1 Dither Method

Delaying the start of each HS-BURST with reference to the last BURST, some random number of UI, accomplishes the desired dithering. This happens naturally in many implementations, but forced dithering ensures a good distribution of starting locations in any system. Within the physical interface there is a UI rate divide by ten counter to produce the SI rate symbol boundaries. If this counter is left running during STALL states, then all HS-BURSTs have the same SI boundaries. That is, the SI clock will be coherent from BURST to BURST, producing maximum EMI. In order to accomplish dithering, this counter should be stopped and restarted from BURST to BURST. Stopping the counter during STALL may be a good practice for power efficiency as well. However, even when the counter is restarted for each HS-BURST, it is possible that the “frames to send”, or “start” signal to the physical interface is generated in a way that produces a poor distribution of symbol boundaries from BURST to BURST, the worst case being the same symbol boundary every BURST. To guarantee a good distribution of BURST to BURST SI starting locations, the “start” signal may be delayed a random number of UI intervals before starting the divide by ten counter to establish the new symbol boundary. In order to adequately randomize the dither delay value, some type of pseudorandom value is needed from BURST to BURST. For example, an 8-bit PRBS might be used to provide the random dither locations. This can be done by ensuring that the PRBS is clocked at least once per HS-BURST. The recommended method is to clock it once at the EOT symbol of each BURST. Figure 66 is an example of a circuit that accomplishes this BURST to BURST starting location dither.

![Figure 66 — Dithering Circuit Example](images/fig-66.png)

**Figure 66 — Dithering Circuit Example**

C.1.1

#### C.1.1 Dither Magnitude

Since the SI rate patterns repeat every 10 UI, the maximum useful dithering spreads starting locations over a 10 UI range. The minimum dither possible is two locations. Spreading the starting locations over just two locations showed significant benefit in simulations. Table 55 shows all of the possible useful dithering ranges. Because of the reduced complexity required to produce a flat dithering distribution when using a power-of-2 (2x) number of starting locations, dithering control is limited to four settings; one location (no dithering), two, four and eight locations. In this case, one, two or three bits of the eight bit PRBS generator can be used directly, with no division of the random number by the dither amount necessary.


**Table 55 — Dithering Ranges**
| Number of Random Start Positions | Starting UI Delay Range | Range from Default Delay | Divide Required? |
|---|---|---|---|
| 1 (no dither) | 4 (default) | [0] | No |
| 2 | 4-5 | [0] [+1] | No |
| 3 | 3-4-5 | [-1] [0] [+1] | Yes |
| 4 | 3-4-5-6 | [-1] [0] [+1] [+2] | No |
| 5 | 2-3-4-5-6 | [-2] [-1] [0] [+1] [+2] | Yes |
| 6 | 2-3-4-5-6-7 | [-2] [-1] [0] [+1] [+2] [+3] | Yes |
| 7 | 1-2-3-4-5-6-7 | [-3] [-2] [-1] [0] [+1] [+2] [+3] | Yes |
| 8 | 1-2-3-4-5-6-7-8 | [-3] [-2] [-1] [0] [+1] [+2] [+3] [+4] | No |
| 9 | 0-1-2-3-4-5-6-7-8 | [-4] [-3] [-2] [-1] [0] [+1] [+2] [+3] [+4] | Yes |
| 10 | 0-1-2-3-4-5-6-7-8-9 | [-4] [-3] [-2] [-1] [0] [+1] [+2] [+3] [+4] [+5] | Yes |

In case a HS-BURST is started to issue a real time critical message over the interface, then the random delay inserted between the “start” signal to the physical interface and the actual start of the BURST adds uncertainty to the delivery time of the message. In order to produce the least uncertainty for this message, a default start delay of half of the maximum dither range should be used when dither is disabled. The range of dither delays is then spread equally around this default delay to produce an uncertainty of approximately plus or minus one half of the maximum dither range.
