---
spec: JESD220G
spec_version: "UFS 4.1"
section: "Annex D"
title: "Annex D (Informative) Board Design Guideline"
parent_sections: []
pdf_pages: "525-525"
printed_pages: "505-505"
has_tables: false
figures: []
---

# Annex D (Informative) Board Design Guideline

Annex D (Informative) Board Design Guideline
D.1

### D.1 Overview

This recommended Board Design Guideline can be used as the input parameters for System Board Simulation, for UFS 4.0 only. The Z(f) values are calculated based on the following assumptions considering UFS4.0 as following; ( Note that if this assumption is not acceptable in any reason, please contact the device vendor and PMIC vendor to define your noise budget in PCB design. ). (1) The currents assumptions for DCR calculation, considering UFS 4.0 A. For VCC/VCCQ/VCCQ2 : 500mA/800mA/600mA i. Z(f) = (V/I)*(1% of PCB noise budget when BUCK type PMIC is used) 1. Z(f) = (2.5V/500mA)*1% = 50 mΩ 2. Z(f) = (1.2V/800mA)*1% = 15 mΩ ( à reflected as 18 in Table D.1 ) 3. Z(f) = (1.8V/600mA)*1% = 30 mΩ ii. Z(f) = (V/I)*(1.5%~2% of PCB noise budget when LDO type PMIC is used) 1. Z(f) = V/I = (2.5V/500mA)*1.5% = 75 mΩ ( 1.5% to give more noise margin to LDO type PMIC in case of VCC ) 2. Z(f) = V/I = (1.2V/800mA)*2% = 30 mΩ ( à reflected as 36 in Table D.1 ) 3. Z(f) = V/I = (1.8V/600mA)*2% = 60 mΩ
(2) Inductance assumptions for Z(f) calculation for AC noise margin, considering UFS 4.0 A. For VCC/VCCQ/VCCQ2 : 1.2nH/0.4nH/0.8nH ( 1% of PCB noise budget ) i. Z(f) = ωL = 2*pi*f*L ii. Z(f=20MHz) = 2 * 3.14 * f(=20MHz) * L (=1.2nH) à 151 ( à reflected as 160 in Table D.1 ) iii. Z(f=20MHz) = 2 * 3.14 * f(=20Mhz) * L (=0.4nH) à 50 iv. Z(f=20MHz) = 2 * 3.14 * f(=20Mhz) * L (=0.8nH) à 100 v. Z(f) for 2MHz~10MHz is 50% of Z(f) for 20Mhz.
