---
spec: M-PHY
spec_version: "v5.0"
section: "1"
title: "1 Introduction"
parent_sections: []
pdf_pages: "21-21"
printed_pages: "1-1"
has_tables: false
figures: []
---

# 1 Introduction

This document describes a serial interface technology with high bandwidth capabilities, which is particularly developed for mobile applications to obtain low pin count combined with very good power efficiency. It is targeted to be suitable for multiple protocols, including UniProSM and DigRFSM v4, and for a wide range of applications. The M-PHY Specification features the following aspects:
- 
BURST mode operation for improved power efficiency
- 
Multiple transmission modes with different bit-signaling and clocking schemes intended for different bandwidth ranges to enable better power efficiency over a huge range of data rates
- 
Multiple transmission speed ranges and rates per BURST mode to further scale bandwidth to application needs, and for mitigation of interference problems. Rates for high-speed mode are fixed, for low-speed modes they are flexible within ranges
- 
Multiple power saving modes, where power consumption can be traded-off against recovery time
- 
Symbol coding (8b10b) for spectral conditioning, clock recovery, and in-band control options for both PHY and Protocol Layer.
- 
Clocking: designed to exploit the benefits of a shared reference clock
- 
Distance: optimized for short interconnect (<10 cm)
- 
Configurability: differences in supported functionality (to reduce cost) and tune for best performance (implementation) without hampering interoperability
- 
Debuggability: receiver has optional eye monitor function
