---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "4.4.1-4.4.6"
title: "4.4.1 Multi-Circular Queue (MCQ) Definition ... 4.4.6 (Informative) Processing Abort in MCQ Mode: An Implementation Example"
parent_sections: ["4  Architectural Overview", "4.4 Multi-Circular Queue for UFSHCI4.0"]
pdf_pages: "20-26"
printed_pages: "10-16"
has_tables: false
figures: ["5", "6", "7", "8"]
---

# 4.4.1 Multi-Circular Queue (MCQ) Definition

A Multi-Circular Queue (MCQ) is a communication mechanism for passing messages from a producer to a consumer.  Circular queues are defined by: A queue entry size, appropriately sized for the largest message to be passed from the producer to the
- 
consumer
- 
A message format such that the producer and consumer can encode the required message within the queue entry
- 
A count of queue entries
- 
A pointer to a host memory region sized to accommodate the count of queue entries
- 
Doorbells indicate zero-based queue entry slots within the host memory region
- 
Doorbells increment from lower to higher integers corresponding with queue entry slots within the host memory region o A wrap condition occurs when a doorbell is incremented such that it is equal or greater to the count of queue entries o A wrap condition resets the doorbell to zero, pointing that doorbell to the start of the host memory region
- 
A head doorbell, written by the consumer, indicating one of the queue entry address offset to the start of host memory region o Writes to the head doorbell indicate to the producer that one or more queue entries have been consumed, creating empty queue entry locations for reuse
- 
A tail doorbell, written by the producer, indicating one of the queue entry address offset to the start of host memory region o A producer writes to the queue entry referenced by the current tail doorbell and then increments the tail doorbell to the next empty queue entry address offset o Writes to the tail doorbell indicate to the consumer that one or more queue entries have been added to the circular queue o Queue entries may only be added when incrementing the tail doorbell would not make it equal to the head doorbell
- 
When the head and tail doorbells are equal, the queue is empty o Note that this definition means there will always be one empty queue entry
- 
When the head and tail doorbells are not equal, the queue contains queue entries

#### 4.4.2 Submission Queue Definition

A Submission Queue (SQ) is a specialized Circular Queue for which the Host SW is the producer and the Host Controller is the consumer.  The Host SW passes messages to the Host Controller indicating submission of new commands to be processed by the UFS device.  Each SQ identifies the CQ which will receive its command completion notification once the HC has completed command processing, including servicing all UPIU traffic required to complete that command.  Details on the SQ data structure can be found in 6.2.1.

#### 4.4.3 Completion Queue Definition

A Completion Queue (CQ) is a specialized Circular Queue for which the Host Controller is the producer and the Host SW is the consumer.  The Host Controller passes messages inside CQ Entries to the Host SW indicating completion of commands.  Each CQ Entry identifies which submission queue the command originated in, and the unique identifier for that command, and command completion status.  Details on the CQ data structure can be found in 6.2.2.

#### 4.4.4 Multiple Queues

The HC shall publish the number of Completion Queues and Submission Queues supported MCQCAP.MAXQ. In order to support 1:1 topology, HC shall implement resources to support MAXQ number of Submission Queues and MAXQ number of Completion Queues. See 5.2.2 for details on the MCQCAP.  In N:1 topology, number of active completion queues will be less than number of active submission queues. Host software should provision queues by configuring the corresponding Submission Queue or Completion Queue configuration region of register space.  When a Queue Attributes write indicates that the queue is active (CQATTR.CQEN or SQATTR.SQEN = 1b), the HC shall begin operation on that circular queue according to type and configuration described within the HCI registers.

#### 4.4.5 Basic MCQ Flow

Before enabling a queue, it must be defined and configured.
- 
Queues Configuration. o Establish base address and doorbells o Establish SQ size, priority, CQ ID mapping o Establish CQ size o Enable queues
- 
Enable mapped CQ
- 
Enable SQ Below is a basic MCQ processing flow during run time. This processing flow depends on Host Controller and Host SW implementation.
- 
Command Submission 1. Host SW writes an Entry to SQ 2. Host SW updates SQ doorbell tail pointer
- 
Command Processing 3. After fetching the Entry, Host Controller updates SQ doorbell head pointer 4. Host controller sends COMMAND UPIU to UFS device
- 
Command Completion 5. Host controller receives RESPONSE UPIU 6. Host controller updates CQ Entry to include RESPONSE UPIU, Status, and Submission Queue ID 7. Host controller updates CQ doorbell tail pointer. Interrupt & status generated 8. Host SW processes Completion Queue Entry 9. Host SW updates CQ doorbell head pointer

![Figure 5 — Multi-Circular Queue Flow](images/fig-5.png)

**Figure 5 — Multi-Circular Queue Flow**

Figure 6 describes how the multiple circular queue mode is working. Host software driver may refer this generic command processing flow to develop the software driver. Host software checks the availability of SQ slot, puts a SQ entry in a SQ and updates the SQ tail index register of the SQ. HCI arbitrates SQs to choose a SQ entry from SQs depending on the Queue priority in SQ Attributes register, and move the chosen SQ entry from the SQ to the HCI Arbitrator’s internal buffer. Then HCI updates SQ header index register since the SQ entry is moved to HCI Arbitrator’s internal buffer. The command will be issued to the target device to execute, and UFS device will execute and return the response to the host. After receiving the response from the device, HCI arbitrator checks the availability of the target CQ, and sends it to the target CQ with the CQ tail index update. And HCI arbitrator removes the corresponding command entry from the HCI internal buffer. Then HCI generates the interrupt to Host software to handle the CQ entry. Host software updates the CQ header index to remove any data structure for that CQ entry from the system memory.

![Figure 6 — Multi-Circular Queue Flow](images/fig-6.png)

**Figure 6 — Multi-Circular Queue Flow**


#### 4.4.6 (Informative) Processing Abort in MCQ Mode: An Implementation Example


![Figure 7 — Three Possible Command Cases when an Abort Request is Issued](images/fig-7.png)

**Figure 7 — Three Possible Command Cases when an Abort Request is Issued**

As Figure 8 on the following page shows, depending on the status of the command, the host controller should clean up the resources related with the aborted command. The following is an exemplar implementation. 1. Host software sets SQRTCy.STOP as ‘1’. The host controller will stop the fetching command from the Submission Queue, and set the SQRTSy.STS bit as ‘1’ to indicate that the SQ is stopped 2. Depending on the status of the command which is requested to be aborted, A. If the command is already completed, then go to step 3. B. If the command is in the Submission Queue and not issued to the device yet, the host controller will mark the command to be skipped in the Submission Queue. The host controller will post to the Completion Queue to update the OCS field with ‘ABORTED’. C. If the command is issued to the device already but there is no response yet from the device, the host software driver issue the Abort task management function to the device for that command. Then the host driver set SQRTCy.ICU as ‘1’ to initiate the clean up the hardware resources. The host controller will post to the Completion Queue to update the OCS field with ‘ABORTED’.  If host software driver receives the ‘task not found’ as the response of the associated task management function, then go to 3. 3. SW set SQRTCy. STOP as ‘0’, host controller set the SQRTSy.STS bit as ‘0’, then resume fetching the command from Submission Queue.

![Figure 8 — Command Abort Flow in MCQ Mode](images/fig-8.png)

**Figure 8 — Command Abort Flow in MCQ Mode**

