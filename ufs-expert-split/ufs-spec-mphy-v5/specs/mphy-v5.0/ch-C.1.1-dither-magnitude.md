---
spec: M-PHY
spec_version: "v5.0"
section: "C.1.1"
title: "C.1.1 Dither Magnitude"
parent_sections: ["Annex C SI Dithering (informative)", "C.1 Dither Method"]
pdf_pages: "224-225"
printed_pages: "204-205"
has_tables: true
figures: []
---

# C.1.1 Dither Magnitude

Since the SI rate patterns repeat every 10 UI, the maximum useful dithering spreads starting locations over a 10 UI range. The minimum dither possible is two locations. Spreading the starting locations over just two locations showed significant benefit in simulations. Table 55 shows all of the possible useful dithering ranges. Because of the reduced complexity required to produce a flat dithering distribution when using a power-of-2 (2x) number of starting locations, dithering control is limited to four settings; one location (no dithering), two, four and eight locations. In this case, one, two or three bits of the eight bit PRBS generator can be used directly, with no division of the random number by the dither amount necessary.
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
