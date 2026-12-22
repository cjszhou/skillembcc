---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "8.1.1-8.1.7"
title: "8.1.1 System Bus Error ... 8.1.7 Hibernate Enter/Exit Error"
parent_sections: ["8 Error Reporting and Handling", "8.1 Error Types"]
pdf_pages: "110-112"
printed_pages: "100-102"
has_tables: false
figures: []
---

# 8.1.1 System Bus Error

There are several sources of errors that could occur on the system bus:
- 
Bad memory pointers. This occurs when host software provides an invalid memory pointer.
- 
Bad operation. This occurs when host controller tries to write to read-only memory.
- 
Protection violation.  This occurs when host controller tries to read/write to protected memory without proper privilege. All these errors are not recoverable. When one of them occurs, host controller shall stop accepting new requests and report the error by setting register IS.SBFES. Host controller optionally generates an interrupt if IE.SBFEE is set.

#### 8.1.2 UIC Error

UIC errors occur within UIC layers of host controller. When a UIC error occurs, host controller shall abort the request and report the error by setting register IS.UE. Host controller optionally generates an interrupt if IE.UEE is set. Host software shall check all of the following registers for the cause of the errors:
- 
UECPA for Host UIC Error Code within PHY Adapter Layer.
- 
UECDL for Host UIC Error Code within Data Link Layer.
- 
UECN for Host UIC Error Code within Network Layer.
- 
UECT for Host UIC Error Code within Transport Layer.
- 
UECDME for Host UIC Error Code within DME subcomponent. Refer to 5.3.5 through 5.3.9 for the error codes of each UIC error register.

#### 8.1.3 UIC Command Error

UIC Command errors are indicated by a non-zero ConfigResultCode or GenericErrorCode field in the UICCMDARG2 register after the UIC Command has completed. These errors are generally recoverable by software.

#### 8.1.4 UTP Error

There are two mechanisms that host controller uses to report a UTP error:
- 
UTP Transfer Request. When a UTP transfer request completes (success or failure as indicated by IS.UTRCS), host software shall check field OCS of UTRD for the request just completed. The field contains the status code for the request. Host software may need to check Transfer Response UPIU's Response, and possibly Sense Data to find out more details for the cause of the error. The host controller does not halt for non-fatal error conditions.
- 
UTP Task Management Request. When a UTP task management request completes (success or failure as indicated by IS.UTMRCS), host software shall check OCS of UTMRD for request status. Host software may need to check Task Management Response UPIU to find out more details for the cause of the error. The host controller does not halt for non-fatal error conditions.

#### 8.1.5 Host Controller Fatal Error

Within host controller errors could occur outside of system bus and UIC subcomponent. These errors are reported as host controller fatal errors.  When a host controller fatal error is detected, the host controller shall set the IS.HCFES bit. If IE.HCFEE is set, the host controller shall generate an interrupt.

#### 8.1.6 Device Error

Device errors are the fatal error conditions that prevent the device from completing any request. They apply the entire device.  When a fatal device error is detected, the host controller shall set the IS.DFES bit. If IE.DFEE is set, the host controller shall generate an interrupt.   Before setting the IS.DFES bit, the host controller shall perform the following steps: 1. Clear UTRLRSR. 2. Clear UTMRLRSR. 3. Clear HCS.UTRLRDY. 4. Clear HCS.UTMRLRDY. 5. Abort all outstanding UTP transfer requests. 6. For each of the outstanding request, update the OCS field of the UTRD corresponding request with DEVICE FATAL ERROR to indicate the reason for theUTP Transfer Request abortion. 7. Abort all outstanding UTP task management requests. For each of the outstanding request, update the OCS field of the UTMRD corresponding request with DEVICE FATAL ERROR to indicate the reason for theUTP Task Management Request abortion. It is recommended to recover the error in the following order: 1. Send DME_ENDPOINT_RESET command to the device. 2. Perform a host controller and device power cycle or hardware reset.

#### 8.1.7 Hibernate Enter/Exit Error

Hibernate Enter/Exit errors occur when the host controller encounters error during UniPro hibernate entering/exiting process. The errors may occur either by manual-hibernate entering/exiting requested explicitly by host software through UIC command or auto-hibernate entering/exiting triggered by AHIT register. When a hibernate enter/exit error occurs, the host controller shall set the IS.UHES (error during hibernate entering) bit or IS.UHXS (error during hibernate exiting) bit. The host controller shall also set HCS.UPMCRS register with PWR_BUSY, PWR_ERROR_CAP, or PWR_FATAL_ERROR depending on the error status.
