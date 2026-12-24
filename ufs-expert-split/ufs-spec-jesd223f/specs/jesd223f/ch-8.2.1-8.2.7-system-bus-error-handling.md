---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "8.2.1-8.2.7"
title: "8.2.1 System Bus Error Handling ... 8.2.7 Hibernate Enter/Exit Error Handling"
parent_sections: ["8 Error Reporting and Handling", "8.2 Error Handling"]
pdf_pages: "112-115"
printed_pages: "102-105"
has_tables: false
figures: []
---

# 8.2.1 System Bus Error Handling

System Bus Errors are serious errors and cannot be recovered.. Whenever System Bus Errors occur, host controller shall use the following procedure to recover: 1. Stop receiving new request by clearing UTRLRSR and UTMRLRSR bits to ‘0’. 2. Assert IS.SBFES. Host software shall use following order to recover from system bus error: 1. Send DME_ENDPOINT_RESET command to the device. 2. Reset the host controller by setting register HCE to ‘0’ and re-initializing host by setting register HCE to ‘1’. These steps ensure that Host Controller and Device are brought into a known state after encountering System Bus error. Optionally, Host and Device may undergo power cycle if systems are not able to recover with the above procedure. The standard does not define ways for the System to recover from such errors as it is out of scope for this specification.

#### 8.2.2 UIC Error Handling

The following are the rules for handling UIC errors:
- 
Except for PA_INIT_ERROR, all other errors indicated in the UECPA and UECDL registers are non- fatal error. UIC recovers by itself.
- 
Errors indicated in the UECN, UECT and UECDME registers need software intervention. UIC doesn't need to be reset.
- 
PA_INIT_ERROR indicated in the UECDL register is fatal should lead to a UIC reset as shown below. When a fatal UIC error occurs, host software shall follow the steps below to recover: 1. Reads UTRLDBR to determine which requests are completed. 2. Checks OCS field of the UTRD for each request completed to determine if there was an error with that request, and if so the host software shall ignore the data in the system memory locations for requests that complete with such error conditions. 3. Save to a list of outstanding and failed request so that they can be optionally re-issue them after host controller reset. 4. Reset the controller by setting register HCE to ‘0’. 5. Wait until HCE is read as ‘0’. 6. Re-initialize the host controller by setting register HCE to ‘1’. 7. Optionally host software can re-issue the saved requests to the host controller.

#### 8.2.3 UIC Command Error Handling

In case the UIC Command Error is caused by DME_GET, DME_SET, DME_PEER_GET or DME_PEER_SET, the ConfigResultCode field in the UICCMDARG2 register carries the cause of the error. This is either an incorrect set of UIC Command parameters or UIC state when UIC cannot be configured. In the case of DME_PEER_GET and DME_PEER_SET, the UIC link may also be in a state where it cannot transfer the UIC configuration command to the Device. The host software should reissue the UIC Command with a correct set of parameters when the UIC is in a state where it can accept UIC Commands.

#### 8.2.4 UTP Error Handling


##### 8.2.4.1 UTP Transfer Request Error Handling

The following is a flow that host software shall use to recover from an error within UTP Transfer Request List: 1. Reads UTRLDBR to determine which requests are still outstanding. 2. Checks OCS field of the UTRD for each request completed to determine if there was an error with that request, and if so the error condition. 3. Clear IS.UTRCS to ‘0’. 4. Host software then either completes the request that had the error and requests still outstanding with error to higher level software, or re-issues these requests to the host controller.

##### 8.2.4.2 UTP Task Management Request Error Handling

The following is a flow that host software shall use to recover from an error within UTP Task Management Request List: 1. Reads UTMRLDBR to determine which requests are still outstanding. 2. Checks OCS field of the UTMRD for each request completed to determine if there was an error with that request, and if so the error condition. 3. Clear IS.UTMRCS to ‘0’. 4. Host software then either completes the request that had the error and requests still outstanding with error to higher level software, or re-issues these requests to the host controller.

#### 8.2.5 Host Controller Error Handling

Host Controller Errors are fatal errors. When this condition occurs, host software should reset by setting register HCE to ‘0’, wait until HCE is read as ‘0’, and then re-initialize the host controller by setting register HCE to ‘1’.

#### 8.2.6 Device Error Handling

Device Errors are fatal errors. When this condition occurs, host software shall follow the same procedure for UIC error handling as described in 8.2.2, except that in addition to resetting UIC, the host software shall reset the device too.

#### 8.2.7 Hibernate Enter/Exit Error Handling

Hibernate Enter/Exit Error occurs when the UniPro link is broken. When this condition occurs, host software should reset the host controller by setting register HCE to ‘0’, re-initialize the host controller by setting register HCE to ‘1', and then start link startup sequence as shown in Figure 23.
