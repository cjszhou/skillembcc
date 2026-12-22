---
spec: UniPro
spec_version: "v1.8"
section: "9.8.2"
title: "9.8.2 Control Primitives"
parent_sections: ["9 Device Management Entity (DME)", "9.8 DME_SAP"]
pdf_pages: "301-314"
printed_pages: "279-292"
has_tables: true
figures: []
---

# 9.8.2 Control Primitives

The Service Primitives in this section are provided for controlling the reset and run mode of the entire UniPro protocol stack. The primitives covered in this section are listed in Table 100.


**Table 100 — DME_SAP Control Primitives**
| Name | Request | Indication | Local | Response Response | Local Confirm | Confirm |
|---|---|---|---|---|---|---|
| DME_POWERON | 9.8.2.1 | – | – | – | 9.8.2.2 | – |
| DME_POWEROFF | 9.8.2.3 | – | – | – | 9.8.2.4 | – |
| DME_ENABLE | 9.8.2.5 | – | – | – | 9.8.2.6 | – |
| DME_RESET | 9.8.2.7 | – | – | – | 9.8.2.8 | – |
| DME_ENDPOINTRESET | 9.8.2.9 | 9.8.2.11 | – | – | 9.8.2.10 | – |
| DME_LINKSTARTUP | 9.8.2.12 | 9.8.2.14 | – | – | 9.8.2.13 | – |
| DME_LINKLOST | – | 9.8.2.15 | – | – | – | – |
| DME_HIBERNATE_ENTER | 9.8.2.16 | 9.8.2.18 | – | – | 9.8.2.17 | – |
| DME_HIBERNATE_EXIT | 9.8.2.19 | 9.8.2.21 | – | – | 9.8.2.20 | – |
| DME_POWERMODE | 9.8.2.22 | 9.8.2.24 | – | – | 9.8.2.23 | – |
| DME_TEST_MODE | 9.8.2.25 | 9.8.2.27 | – | – | 9.8.2.26 | – |
| DME_ERROR | – | 9.8.2.28 | – | – | – | – |
| DME_QoS | – | 9.8.2.29 | – | – | – | – |

Table 101 lists the parameters that appear in the DME_SAP control primitives.


**Table 101 — DME_SAP Control Primitive Parameters**
| Name | Type | Valid Range | Value | Description |
|---|---|---|---|---|
| GenericErrorCode | Enum | SUCCESS | 0 | Report the outcome of the operation as SUCCESS or FAILURE |
|  |  | FAILURE | 1 |  |
| ResetLevel | Enum | COLD | 0 | Select whether a Warm or a Cold reset should be performed |
|  |  | WARM | 1 |  |
| TxPowerMode, RxPowerMode | Enum | Fast | 1 | Specifies the requested power mode |
|  |  | Slow | 2 |  |
|  |  | FastAuto | 4 |  |
|  |  | SlowAuto | 5 |  |
| LocalL2TimerData | Struct | N/A | N/A | Data structure containing required local timer values for power mode change (see Table 102) |
| RemoteL2TimerData | Struct | N/A | N/A | Data structure containing required peer timer values for power mode change (see Table 102) |
| PowerChangeResultCode | Enum | See Table 9 |  |  |
| LayerNumber | Enum | DME | 0x5 | The layer that reported the error indicated by LayerErrorCode |
|  |  | T | 0x4 |  |
|  |  | N | 0x3 |  |
|  |  | DL | 0x2 |  |
|  |  | PA (and PHY) | 0x1 |  |
| LayerErrorCode | Integer | N/A |  | A layer specific error code reported back to the DME (See relevant layer chapter for the list of error codes and also Table 103) |
| QoSSource | Enum | TX | 0x1 | Outbound Link quality degradation expected |
|  |  | RX | 0x2 | Inbound Link quality degradation expected |
|  |  | PA_INIT | 0x3 | PA_INIT count exceeded, indicating a problem of either inbound or outbound Link (or both) |

Table 102 defines the LocalL2TimerData and RemoteL2TimerData organization. Values in the “Order” column correspond to the elements of the PAPowerModeUserData parameter in the PACP_PWR_req frame (see Figure 29) and the PACP_PWR_cnf frame (see Figure 30) Unused and reserved bits should be set to ‘1’.


**Table 102 — L2 Timer Data Structure**
| Order | Element | Type1 | Description |
|---|---|---|---|
| 0 | DL_FC0ProtectionTimeOutVal | Integer | Flow control protection timeout value for TC0 |
| 1 | DL_TC0ReplayTimeOutVal | Integer | Replay timeout value for TC0 |
| 2 | DL_AFC0ReqTimeOutVal | integer | AFC request timeout value for TC0 |
| 3 | DL_FC1ProtectionTimeOutVal | Integer | Flow control protection timeout value for TC1 |
| 4 | DL_TC1ReplayTimeOutVal | Integer | Replay timeout value for TC1 |
| 5 | DL_AFC1ReqTimeOutVal | integer | AFC request timeout value for TC1 |
| 6 | reserved for TC2 | Integer | – |
| 7 | reserved for TC2 | Integer | – |
| 8 | reserved for TC2 | integer | – |
| 9 | reserved for TC3 | Integer | – |
| 10 | reserved for TC3 | Integer | – |
| 11 | reserved for TC3 | integer | – |

1 16-bit integer Table 103 provides further references to the specific definition of the LayerErrorCode (see Table 101) in each layer.


**Table 103 — LayerErrorCode Mapping**
| Layer | Layer Indicator | LayerErrorCode | Reference |
|---|---|---|---|
| PA | 1.5 | PHYDirection | Table 11 |
| DL | 2 | DLErrorCode | Table 38 |
| N | 3 | L3DiscardReasonCode | Table 57 |
| T | 4 | L4DiscardReasonCode | Table 76 |


##### 9.8.2.1 DME_POWERON.req

Support for this primitive is optional. However, if an implementation supports this primitive, it shall implement it as described in this section. The DME_POWERON.req primitive is used to power on the layers L1.5 through L4 connected to the DME. The semantics of this primitive are: DME_POWERON.req( ) When Generated This primitive is generated when the DME User powers on the UniPro stack. Effect on Receipt The UniPro stack layers are powered on by the DME. The UniPro stack, via DME, shall be able to receive and respond to DME_POWERON.req, even in the POWEREOFF state.

##### 9.8.2.2 DME_POWERON.cnf_L

Support for this primitive is optional. If the DME_POWERON.req primitive is supported by an implementation, it shall also support the DME_POWERON.cnf_L primitive as described in this section. The DME_POWERON.cnf_L primitive is used as a local confirm for the DME_POWERON.req primitive. The semantics of this primitive are: DME_POWERON.cnf_L( GenericErrorCode ) When Generated This primitive is generated when powering on all the UniPro stack layers has been completed. Effect on Receipt The DME User knows that the DME has powered on all the UniPro stack layers.

##### 9.8.2.3 DME_POWEROFF.req

Support for this primitive is optional. However, if an implementation supports this primitive, it shall implement it as described in this section. The DME_POWEROFF.req primitive is used to power off the layers L1.5 through L4 connected to the DME. The semantics of this primitive are: DME_POWEROFF.req( ) When Generated This primitive is generated when the DME User powers off the UniPro stack. Effect on Receipt The UniPro stack layers are powered off by the DME.

##### 9.8.2.4 DME_POWEROFF.cnf_L

Support for this primitive is optional. If the DME_POWEROFF.req primitive is supported by an implementation, it shall also support the DME_POWEROFF.cnf_L primitive as described in this section. The DME_POWEROFF.cnf_L primitive is used as a local confirm for the DME_POWEROFF.req primitive. The semantics of this primitive are: DME_POWEROFF.cnf_L( GenericErrorCode ) When Generated This primitive is generated when the powering off all the UniPro stack layers has been completed. Effect on Receipt The DME User knows that the DME has powered off the UniPro stack layers.

##### 9.8.2.5 DME_ENABLE.req

The DME User uses this primitive to enable the UniPro stack. The semantics of this primitive are: DME_ENABLE.req( ) When Generated This primitive is generated when the DME User wants to enable the UniPro stack. Effect on Receipt The layers are enabled in order from bottom to top by the DME.

##### 9.8.2.6 DME_ENABLE.cnf_L

This primitive is generated when the enable procedure has been completed. The semantics of this primitive are: DME_ENABLE.cnf_L( GenericErrorCode ) When Generated This primitive is generated when the enable procedure has been completed. Effect on Receipt The DME User knows that the DME has enabled all the layers.

##### 9.8.2.7 DME_RESET.req

The DME_RESET.req primitive shall be used to reset the DME and the UniPro stack layers L1.5 through L4 connected to it. The semantics of this primitive are: DME_RESET.req( ResetLevel ) When Generated This primitive is generated when the DME User resets the UniPro stack through the DME. Effect on Receipt The UniPro stack is reset and changes state to the Disabled state.

##### 9.8.2.8 DME_RESET.cnf_L

The DME_RESET.cnf_L primitive shall be used as a local confirm for the DME_RESET.req primitive. The semantics of this primitive are: DME_RESET.cnf_L( ) When Generated This primitive is generated when reset process has been completed. Effect on Receipt The DME User knows that the DME has completed the reset process.

##### 9.8.2.9 DME_ENDPOINTRESET.req

The DME_ENDPOINTRESET.req primitive shall be used to send an EndPointReset request command to the Link Endpoint. The semantics of this primitive are: DME_ENDPOINTRESET.req( ) When Generated This primitive is generated when the DME User request the DME to perform a reset of the Endpoint. Effect on Receipt The EndPointReset command is sent by the local PA Layer to the Link Endpoint.

##### 9.8.2.10 DME_ENDPOINTRESET.cnf_L

The DME_ENDPOINTRESET.cnf_L primitive shall be used as a local confirmation for the reception of the DME_ENDPOINTRESET.req primitive by the DME. The semantics of this primitive are: DME_ENDPOINTRESET.cnf_L( GenericErrorCode ) When Generated This primitive is generated when EndPointReset command has been sent by the local PA Layer. Effect on Receipt The DME User knows that the EndPointReset command has been sent by the local PA Layer.

##### 9.8.2.11 DME_ENDPOINTRESET.ind

The DME_ENDPOINTRESET.ind primitive shall be used to indicate that the EndPointReset request has been received. The semantics of this primitive are: DME_ENDPOINTRESET.ind( ) When Generated This primitive is generated to the DME User when the EndPointReset response is received by the local PA Layer. Effect on Receipt No automatic reset shall be performed, but it is up to DME User to respond accordingly.

##### 9.8.2.12 DME_LINKSTARTUP.req

The DME_LINKSTARTUP.req primitive shall be used to start the UniPro Link up. The semantics of this primitive are: DME_LINKSTARTUP.req( ) When Generated This primitive is generated when the DME User requests the DME to start the UniPro Link up process. Effect on Receipt First the DME starts the local PA Layer and then the local DL Layer with dedicated primitives in the PA_LM and DL_LM SAPs.

##### 9.8.2.13 DME_LINKSTARTUP.cnf_L

The DME_LINKSTARTUP.cnf_L primitive shall be used as a local confirm for the DME_LINKSTARTUP.req primitive. The semantics of this primitive are: DME_LINKSTARTUP.cnf_L( GenericErrorCode ) When Generated This primitive is generated when the start-up process has been completed successfully or error is encountered. The success or failure is reported in the primitive parameter. the DME passes this confirmation to the DME User. Effect on Receipt If the Link start-up process was successful, the DME User knows that the UniPro Link is in the LinkUp state. Otherwise the Link remains in the LinkDown state.

##### 9.8.2.14 DME_LINKSTARTUP.ind

The DME_LINKSTARTUP.ind primitive shall be used as an indication that Link start-up process has been initiated by the peer of the Link. The semantics of this primitive are: DME_LINKSTARTUP.ind( ) When Generated This primitive is generated when the Link is in LinkDown state and the DME receives the PA_LM_LINKSTARTUP.ind primitive from the local PA Layer, which indicates the peer is trying to establish a Link. Effect on Receipt The local DME User responds with DME_LINKSTARTUP.req primitive to complete the Link start-up process.

##### 9.8.2.15 DME_LINKLOST.ind

The DME_LINKLOST.ind primitive shall be used as an indication that Link is lost. The semantics of this primitive are: DME_LINKLOST.ind( ) When Generated This primitive is generated when the Link is in LinkUp state or Hibernate state and the DME receives the PA_LM_LINKSTARTUP.ind primitive from the local PA Layer. This indicates a condition where the peer is trying to re-establish a Link and the Link is lost. Effect on Receipt The Link is put in the LinkLost state and the DME User must apply a DME_RESET to redo the boot sequence and get to the LinkUp state.

##### 9.8.2.16 DME_HIBERNATE_ENTER.req

The DME_HIBERNATE_ENTER.req primitive shall be used in LinkUp to put the Link and all the UniPro layers into the Hibernate state to save power. The semantics of this primitive are: DME_HIBERNATE_ENTER.req( ) When Generated This primitive is generated when the DME User requests the Link to move into the Hibernate state. Effect on Receipt The Hibernate state entering process, which is carried out by the DME, layer by layer, is started. In LinkUp state, the local PA Layer communicates the Hibernate state change with the peer. The local PA Layer indicates the change of state (to the hibernate state) to the DME.

##### 9.8.2.17 DME_HIBERNATE_ENTER.cnf_L

The DME_HIBERNATE_ENTER.cnf_L primitive shall be used as a local confirmation for the DME_HIBERNATE_ENTER.req primitive. The semantics of this primitive are: DME_HIBERNATE_ENTER.cnf_L( GenericErrorCode ) When Generated This primitive is generated as a local confirmation for the hibernate enter request. Effect on Receipt If no error is returned the process to go into hibernate state continues.

##### 9.8.2.18 DME_HIBERNATE_ENTER.ind

The DME_HIBERNATE_ENTER.ind primitive shall be used to indicate the completion of the Hibernate Enter sequence. The PowerChangeResultCode parameter shall indicate if the procedure has succeeded or not. The procedure has succeeded if the returned PowerChangeResultCode value is either PWR_LOCAL or PWR_REMOTE. In this case, the Link is in the Hibernate state. Both ends of the Link receive this primitive. The semantics of this primitive are: DME_HIBERNATE_ENTER.ind( PowerChangeResultCode ) When Generated This primitive is generated when the hibernate entering process has been completed and the Link state is changed to the Hibernate state if the process was successful. Effect on Receipt The DME User knows that the DME has completed its part of the hibernate enter process successfully or if an error was encountered during the process.

##### 9.8.2.19 DME_HIBERNATE_EXIT.req

The DME_HIBERNATE_EXIT.req primitive shall be used to get the Link out of the Hibernate state. The semantics of this primitive are: DME_HIBERNATE_EXIT.req( ) When Generated This primitive is generated when the DME User requests the DME to get the Link out of the Hibernate state. Effect on Receipt The Hibernate exit process, which is carried out by the DME, layer by layer, is started. When exiting from Hibernate into LinkUp state, the local PA Layer communicates the Hibernate exit with the peer. The local PA Layer indicates the change of state (out of the hibernate state) back to the DME.

##### 9.8.2.20 DME_HIBERNATE_EXIT.cnf_L

The DME_HIBERNATE_EXIT.cnf_L primitive shall be used as a local confirmation for the DME_HIBERNATE_EXIT.req primitive. The semantics of this primitive are: DME_HIBERNATE_EXIT.cnf_L( GenericErrorCode ) When Generated This primitive is generated as a local confirmation for the hibernate exit request. Effect on Receipt If no error is returned the process to exit the Hibernate state proceeds.

##### 9.8.2.21 DME_HIBERNATE_EXIT.ind

The DME_HIBERNATE_EXIT.ind primitive shall be used to indicate the completion of the Hibernate Exit sequence. The PowerChangeResultCode parameter shall indicate if the procedure has succeeded or not. The procedure has succeeded if the returned PowerChangeResultCode value is either PWR_LOCAL or PWR_REMOTE. In this case the Link has left the Hibernate state. Both ends of the Link receive this primitive. The semantics of this primitive are: DME_HIBERNATE_EXIT.ind( PowerChangeResultCode ) When Generated This primitive is generated when the hibernate exit process has been completed successfully by the DME and the Link state is changed to the LinkUp state. Otherwise an error shall indicate failure of the exit process. Effect on Receipt The DME User knows that the DME has completed its part of the hibernate exit process successfully and the Link is now in the LinkUp state. If the hibernate process has failed an error shall be reported.

##### 9.8.2.22 DME_POWERMODE.req

This primitive shall be used to change the power mode of the Link (See Section 5 and Section 6 for more information about power mode change). The requested UniPro power mode and all the Data Link Layer timer required for the power mode change are provided as parameters. Attributes defining the PHY parameters for the new power mode change shall be configured by the DME User before issuing the DME_POWERMODE.req primitive. The semantics of this primitive are: DME_POWERMODE.req( TxPowerMode, RxPowerMode, LocalL2TimerData, RemoteL2TimerData ) When Generated This primitive is generated when the DME User wants the DME to change the power mode of the Link. Effect on Receipt The DME completes the power mode change process.

##### 9.8.2.23 DME_POWERMODE.cnf_L

The DME_POWERMODE.cnf_L primitive shall be used as a local confirmation for the DME_POWERMODE.req primitive. The semantics of this primitive are: DME_POWERMODE.cnf_L( GenericErrorCode ) When Generated This primitive is generated as a local confirmation for the DME_POWEMODE.req primitive including possible error code if the power mode change is impossible due to an invalid set of parameters provided or for any other reason. Effect on Receipt The DME User knows that the power mode change process will take place.

##### 9.8.2.24 DME_POWERMODE.ind

This indication shall be used to indicate that the DME, PA Layer, or DL Layer part of the power mode change has been completed. Both ends receive this indication. The semantics of this primitive are: DME_POWERMODE.ind( PowerChangeResultCode ) When Generated This primitive is generated when the power mode has been changed. Effect on Receipt The DME User knows that the power mode change has been completed.

##### 9.8.2.25 DME_TEST_MODE.req

This primitive shall be supported by a Host and is optional for a Peripheral. However, if an implementation supports this primitive, it shall implement it as described in this section. This primitive is used to put the peer Device into test mode. The semantics of this primitive are: DME_TEST_MODE.req( ) When Generated This primitive is generated by the DME User to put the peer Device in to a given test mode. Effect on Receipt The DME forwards the request to the local PA Layer by generating the PA_LM_TEST_MODE.req primitive.

##### 9.8.2.26 DME_TEST_MODE.cnf_L

This primitive shall be supported by a Host and is optional for a Peripheral. If the DME_TEST_MODE.req primitive is supported by an implementation, it shall also support the DME_TEST_MODE.cnf_L primitive as described in this section. This primitive inform the DME User that the sequence to put the peer Device in to a given test mode was sent. The semantics of this primitive are: DME_TEST_MODE.cnf_L( GenericErrorCode ) When Generated This primitive is generated after reception of the PA_LM_TEST_MODE.cnf_L primitive indicating that the request was sent to the peer Device. Effect on Receipt The DME User knows that peer Device is in the given test mode.

##### 9.8.2.27 DME_TEST_MODE.ind

This primitive is used to indicate to the DME User, that the UniPro stack has been put in to a certain test mode. The semantics of this primitive are: DME_TEST_MODE.ind( ) When Generated This primitive is generated when the DME receives the PA_LM_TEST_MODE.ind primitive. Effect on Receipt The DME User knows that the UniPro stack is not in a normal operation mode anymore, but in a given test mode.

##### 9.8.2.28 DME_ERROR.ind

This primitive is used to indicate to the DME User, that a layer in the UniPro stack has encountered an error condition. The information forwarded to the DME user differs by layer:
- For the Transport layer (L4), the T_LM_DISCARD.ind information is forwarded to the DME
User.
- For the Network layer (L3), the N_LM_DISCARD.ind information is forwarded to the DME User.
- For the Data Link layer (L2), the DL_LM_ERROR.ind information is forwarded to the DME
User.
- For the PA Layer (L1.5), the PA_LM_PHY_RESET.ind information is forwarded to the DME
User. The semantics of this primitive are: DME_ERROR.ind( LayerNumber, LayerErrorCode ) LayerNumber follows the definition in Table 101. The LayerErrorCode is defined in Table 103. When Generated This primitive is generated when the DME receives an error indication primitive from one of the UniPro layers. Effect on Receipt The DME User knows that the UniPro stack has encountered an error condition and acts accordingly.

##### 9.8.2.29 DME_QoS.ind

This primitive is used to indicate to the DME User that a PHY Link degradation has been monitored. The Link degradation may not be severe enough to trigger a fatal Link error, but the DME User might need to take corrective action. The semantics of this primitive are: DME_QoS.ind( QoSSource) QoSSource follows the definition in Table 101. When Generated This primitive is generated when one of the QoS thresholds being overstepped. Effect on Receipt The DME User knows that the UniPro stack has encountered a Quality of Service degradation and acts accordingly.
