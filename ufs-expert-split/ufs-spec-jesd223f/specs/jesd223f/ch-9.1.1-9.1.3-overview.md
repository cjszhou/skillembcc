---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "9.1.1-9.1.3"
title: "9.1.1 Overview ... 9.1.3 Tweak"
parent_sections: ["9 (Informative) Encryption Engine Details", "9.1 AES-XTS"]
pdf_pages: "115-116"
printed_pages: "105-106"
has_tables: true
figures: ["27"]
---

# 9.1.1 Overview

The AES-XTS algorithm is defined in IEEE standard 1619-2007 for cryptographic protection of data on block oriented storage devices. It is a tweakable block cipher that acts on data units of 128 bits or more, using AES as the underlying block cipher. Although the AES-XTS specification specifies method for encrypting data unit sizes that are not multiple of 128 bits, UFS host encryption only operates on data unit sizes that are multiple of 128 bits. Therefore, only the portion of the algorithm that is relevant to the processing of data units multiple of 128 bits, and is referred to as XEX, is used.

![Figure 27 — AES-XTS Encryption](images/fig-27.png)

**Figure 27 — AES-XTS Encryption**

Figure 27 illustrates an overview of the encryption of a unit of data using the AES-XTS algorithm for data unit sizes that is multiple of 128 bits, AES-XEX.

#### 9.1.2 Data Unit Size

The AES-XTS algorithm encrypts a data unit at a time. The Supported Data Unit Size Bitmask (SDUSB) field in the Crypto Capability specifies the data unit sizes permitted to be used when performing the encryption. The Data Unit Size (DUSIZE) field in the Crypto Configuration is used for selecting one of the permitted data unit sizes. For example, to select a data unit size of 4096 bytes, bit 3 of DUSIZE field is set, and DUSIZE = 08h.

#### 9.1.3 Tweak

One of the inputs to the encryption of a data unit is the tweak, “ i” in the diagram above. This is a 128 bit value that is unique for a given data unit.  In UFS host encryption engine, the Data Unit Number (DUN) of the data unit encrypted is used for generating the tweak as follows: i = Data Unit Number (DUN) || 00000… (128 bits) For the first data unit of a transaction, the Data Unit Number is initialized with the value of the DUN field of the UTRD. For subsequent data units, the offset Data Unit Number is recalculated at the start of every data unit. For a different method of forming the tweak, a different Algorithm ID shall be specified and the formulation, as well as the method to calculate DUN, shall be clearly defined.
