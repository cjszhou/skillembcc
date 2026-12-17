---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.3.3-5.3.5"
title: "5.3.3 Offset 2Ch: HCSEXT – Host Controller Status Extended ... 5.3.5 Offset 34h: HCE – Host Controller Enable"
parent_sections: ["5 UFS Host Controller Register Interface", "5.3 Operation and Runtime Registers"]
pdf_pages: "42-45"
printed_pages: "32-35"
has_tables: true
figures: []
---

# 5.3.3 Offset 2Ch: HCSEXT – Host Controller Status Extended

| Bit | Type |  | Reset Description |
|---|---|---|---|
| 04 | RW | 0 | UIC Power Mode Status Enable (UPMSE): When set and IS.UPMS is set, the controller shall generate an interrupt. |
| 03 | RW | 0 | UIC Test Mode Status Enable (UTMSE): When set and IS.UTMS is set, the controller shall generate an interrupt. |
| 02 | RW | 0 | UIC Error Enable (UEE): When set and IS.UEE is set, the controller shall generate an interrupt. |
| 01 | RW | 0 | UIC DME_ENDPOINTRESET (UDEPRIE): When set and IS. UDEPRI is set, the controller shall generate an interrupt. |
| 00 | RW | 0 | UTP Transfer Request Completion Enable (UTRCE): When set and IS.UTRCS is set, the host controller shall generate an interrupt, when host controller is operating in Legacy Single Doorbell mode (Config.QT = 0). |

The following fields are provided by host controller for an error condition detected within UTP layer. They are valid only when UTPES is set. They are automatically reset by host controller when UTPES is cleared. In case multiple UTP errors occur before UTPES is cleared, the first UTP error is kept in the following fields.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:08 | RO | 0 | Reserved |
| 07:04 | RO | 0 | EXT_IID of UTP Error (EXT_IIDUTPE): The EXT_IID of the command that a UTP error occurs during execution of the command. |
| 03:00 | RO | 0 | IID of UTP Error (IIDUTPE): The ID of the command that a UTP error occurs during execution of the command. |


#### 5.3.4 Offset 30h: HCS – Host Controller Status

The following fields are provided by host controller for an error condition detected within UTP layer. They are valid only when UTPES is set. They are automatically reset by host controller when UTPES is cleared. In case multiple UTP errors occur before UTPES is cleared, the first UTP error is kept in the following fields.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:12 | RO | 0 | Bit[31:24] – Target LUN of UTP error (TLUNUTPE): The LUN of the command that a UTP error occurs during execution of the command. Bit[23:16] – Task Tag of UTP error (TTAGUTPE): The Task Tag of the command that a UTP error occurs during execution of the command. Bit[15:12] - UTP Error Code (UTPEC): Indicate that the error code of a UTP layer error. Value Description Reject UPIU has invalid EXT_IID, IID, Task Tag or LUN. This error occurs when UFS host receives Reject UPIU from UFS 0h device, but there is no pending Transfer Request nor pending Task Management Request with matching EXT_IID, IID, Task Tag or LUN. 1h Invalid UPIU type. Inbound UPIU associated with Transfer Request has invalid EXT_IID, IID, Task Tag or LUN. This error occurs when UFS 2h host receives inbound UPIU from UFS device that is associated with Transfer Request, but there is no pending Transfer Request with matching Task Tag or LUN. Inbound UPIU associated with Task Management Request has invalid EXT_IID, IID, Task Tag or LUN. This error occurs when UFS host receives inbound UPIU from UFS device that is 3h associated with Task Management Request, but there is no pending Task Management Request with matching EXT_IID, IID, Task Tag or LUN. 4h - Fh Reserved |
| 11 | RO | 0 | Reserved |


| error. Value | Description |
|---|---|
| 0h | Reject UPIU has invalid EXT_IID, IID, Task Tag or LUN. This error occurs when UFS host receives Reject UPIU from UFS device, but there is no pending Transfer Request nor pending Task Management Request with matching EXT_IID, IID, Task Tag or LUN. |
| 1h | Invalid UPIU type. |
| 2h | Inbound UPIU associated with Transfer Request has invalid EXT_IID, IID, Task Tag or LUN. This error occurs when UFS host receives inbound UPIU from UFS device that is associated with Transfer Request, but there is no pending Transfer Request with matching Task Tag or LUN. |
| 3h | Inbound UPIU associated with Task Management Request has invalid EXT_IID, IID, Task Tag or LUN. This error occurs when UFS host receives inbound UPIU from UFS device that is associated with Task Management Request, but there is no pending Task Management Request with matching EXT_IID, IID, Task Tag or LUN. |
| 4h - Fh Reserved | Reserved |


| 10:08 | RO | 0 | UIC Power Mode Change Request Status (UPMCRS): Indicate that the status of a UIC layer request for power mode change. Value Description PWR_OK. The request was accepted. 0h PWR_LOCAL. The local request was successfully applied. 1h PWR_REMOTE.The remote request was successfully 2h applied. PWR_BUSY.The request was aborted due to concurrent 3h requests. PWR_ERROR_CAP.The request was rejected because the 4h requested configuration exceeded the Link’s capabilities. PWR_FATAL_ERROR. The request was aborted due to a 5h communication problem. The Link may be inoperable. Reserved 6h - 7h |
|---|---|---|---|
| 07:04 | RO | 0 | Reserved. |
| 03 | RO | 0 | UIC COMMAND Ready (UCRDY): This field indicates whether the host controller is ready to process UIC COMMAND. Host software shall only set the UICCMD if HCS.UCRDY is set to ‘1’. |
| 02 | RO | 0 | UTP Task Management Request List Ready (UTMRLRDY): This field is set to ‘1’ when the host controlleris ready to Task Management requests. This field is cleared to ‘0’ by host controller when one of the following conditions occur: • The device presence is not detected; • UTP Task Management Request List is full; • There is an error with host controller or device that is not command specific. Host software shall only set the UTMRLRSR register if HCS.UTMRLRDY is set to ‘1’. |
| 01 | RO | 0 | UTP Transfer Request List Ready (UTRLRDY): This field indicates whether the host controller is ready to process UTP Transfer Request. This field is cleared to ‘0’ by host controller when one of the following conditions occur: • The device presence is not detected; • UTP Transfer Request List is full; • There is an error with host controller or device that is not command specific. Host software shall only set the UTRLRSR bit to ‘1’ if HCS. UTRLRDY is set to ‘1’. |
| 00 | RO | 0 | Device Present (DP): This field is set to ‘1’ after host controller receive ‘SUCCESS’ return code on the response of the DME_LINKSTARTUP UIC CMD during host controller initialization when an UFS device is detected at physical link that is attached to the controller. This field is cleared to ‘0’ when no UFS device is detected or host controller unable to communicate with the attached device successfully. |


| Value | UIC layer request for power mode change. Description |
|---|---|
| 0h | PWR_OK. The request was accepted. |
| 1h | PWR_LOCAL. The local request was successfully applied. |
| 2h | PWR_REMOTE.The remote request was successfully applied. |
| 3h | PWR_BUSY.The request was aborted due to concurrent requests. |
| 4h | PWR_ERROR_CAP.The request was rejected because the requested configuration exceeded the Link’s capabilities. |
| 5h | PWR_FATAL_ERROR. The request was aborted due to a communication problem. The Link may be inoperable. |
| 6h - 7h Reserved. | Reserved |


#### 5.3.5 Offset 34h: HCE – Host Controller Enable


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:02 | RO | 0 | Reserved |
| 01 | RW | 0 | Crypto General Enable (CGE): Enable/Disable bit for Crypto Engine Bit Value Description Disable cryptographic operations for all transactions 0 Enable cryptographic operations for transactions where UTRD.CE 1 = 1 |
| 00 | RW | 0 | Host Controller Enable (HCE): When HCE is ‘0’ and software writes ‘1’, the host controller hardware shall execute the step 2 described in 7.1.1 of this standard, including reset of the host UTP and UIC layers. When the initialization process is completed, host controller will set the register to ‘1’. When HCE is ‘1’ and software writes ‘0’, host controller will disable the host controller hardware and the device attached. Host controller will clear the register to ‘0’ after completing disable operation. Software shall wait until HCE = ‘0’ to conclude host controller disable. Mechanisms which enable reactivation of the host controller by software (e.g. HCE) shall be available. Writing ‘0’ when HCE = ‘0’, and writing ‘1’ when HCE = ‘1’ shall have no effect. Bit Value Description 0 Disable 1 Enable |


| Bit Value | Description |
|---|---|
| 0 | Disable cryptographic operations for all transactions |
| 1 | Enable cryptographic operations for transactions where UTRD.CE = 1 Host Controller Enable (HCE): When HCE is ‘0’ and software writes ‘1’, the host |
| 0 | Disable |
| 1 | Enable |

