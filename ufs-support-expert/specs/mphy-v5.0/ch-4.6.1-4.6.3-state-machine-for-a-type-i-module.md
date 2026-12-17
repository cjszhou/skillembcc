---
spec: M-PHY
spec_version: "v5.0"
section: "4.6.1-4.6.3"
title: "4.6.1 State Machine for a Type-I MODULE ... 4.6.3 State Machine Structure and State Categories"
parent_sections: ["4 Architecture and Operation", "4.6 State Machines"]
pdf_pages: "42-47"
printed_pages: "22-27"
has_tables: false
figures: ["6", "7", "8", "9"]
---

# 4.6.1 State Machine for a Type-I MODULE

Specific features of a Type-I MODULE include the following:
- 
PWM self-clocked LS signaling
- 
Operation with shared reference clock
- 
Fully embedded control within the LANE (additional auxiliary signals are not required) State machines for Type-I M-TX and M-RX are shown in Figure 6 and Figure 7, respectively, and explained in the sections that follow.

![Figure 6 — State Diagram for Type I M-TX](images/fig-6.png)

**Figure 6 — State Diagram for Type I M-TX**


![Figure 7 — State Diagram for Type I M-RX](images/fig-7.png)

**Figure 7 — State Diagram for Type I M-RX**


#### 4.6.2 State Machine for a Type-II MODULE

Specific features of a Type-II MODULE include the following:
- 
System-Clock-Synchronous LS signaling (SYS)
- 
Requires availability of a shared reference clock
- 
Partially embedded control within the LANE (some state transitions require additional auxiliary control signals) State machines for Type-II M-TX and M-RX are shown in Figure 8 and Figure 9, respectively, and explained in the sections that follow.

![Figure 8 — State Diagram for Type II M-TX](images/fig-8.png)

**Figure 8 — State Diagram for Type II M-TX**


![Figure 9 — State Diagram for Type II M-RX](images/fig-9.png)

**Figure 9 — State Diagram for Type II M-RX**


#### 4.6.3 State Machine Structure and State Categories

Each state machine encompasses two operating modes, HS-MODE and LS-MODE, which include a data transmission (BURST) state and a MODE-specific power saving (SAVE) state. STALL is the SAVE state of HS-MODE, and SLEEP of LS-MODE. The BURST state of LS-MODE is denoted as PWM-BURST for a Type-I MODULE, and SYS-BURST for a Type-II MODULE, in alignment with the signaling scheme. Each mode has the following states:
- 
HS-MODE: STALL, HS-BURST
- 
LS-MODE (Type-I MODULE): SLEEP, PWM-BURST
- 
LS-MODE (Type-II MODULE): SLEEP, SYS-BURST Therefore, each state machine includes only two BURST states. A MODULE may support LS-MODE only. BURST states for each MODULE type are as follows:
- 
PWM-BURST (Type-I MODULE only)
- 
SYS-BURST (Type-II MODULE only)
- 
HS-BURST (Type-I and Type-II MODULEs, optional) BURST states contain sub-FSMs, which are specified in Section 4.7.2. Each state machine contains five SAVE states with a stationary LINE state. There is a specific SAVE state for each operating MODE, an ultra-low power state (HIBERN8), and two system-controlled power saving states for which the interface is no longer functional.
- 
STALL (HS-MODE)
- 
SLEEP (LS-MODE)
- 
HIBERN8 (Ultra-low power state where configuration is retained)
- 
DISABLED (POWERED, but not enabled due to a Power-on Reset, or a local RESET via the Protocol Interface (Type-II MODULE only))
- 
UNPOWERED (No power supply) Furthermore, the following state is special purposes BREAK states:
- 
LINE-RESET (Embedded remote reset via the LINE) Finally, there are some global state names that are not additional unique states, but are aliases for a subset of the states according to common characteristics. The following names are global state names:
- 
POWERED (any state in the state machine, except UNPOWERED)
- 
ACTIVATED (all states within HS-MODE or LS-MODE taken together) An M-RX state transition is triggered by either a LINE or Protocol Interface (PIF) event. A LINE event is either a LINE state transition, LINE state sequence or a bit sequence in the applied signaling format. Some trigger events are also conditional on configuration settings.
