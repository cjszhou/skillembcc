---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "4.4.7"
title: "4.4.7 (Informative) Task Management in MCQ Mode"
parent_sections: ["4  Architectural Overview", "4.4 Multi-Circular Queue for UFSHCI4.0"]
pdf_pages: "26-28"
printed_pages: "16-18"
has_tables: false
figures: []
---

# 4.4.7 (Informative) Task Management in MCQ Mode

MCQ does not provide task management mechanism for each Submission Queue. Hence, even in MCQ mode, task management is to be performed using the existing 8-bits UTP Task Management Request List DoorBell Register (UTMRLDBR). Though other implementations of task management are possible in MCQ mode, this narrative presents a simple approach. In MCQ, task management is handled entirely by SW. HW controller or device works same as legacy. The legacy task management process becomes the central, common process in MCQ mode. All task managements are done by this central process. SQ specific processes, that requires management service for any task that they initiated, uses inter-process communication to pass on all relevant task information to the admin process, which in turn executes the task management operation and returns final status to the calling SQ process. 1. All SQ processes use piped or socket IPC to request task management process for any task management they need. 2. When SQ process calls a function of task management process via pipe or socket, task management process launches the task management request to HW controller. 3. Task management process maintains a map of {IID_Ext, IID} -> socket 4. When task management response arrives, it uses {IID_Ext, IID} to dereference the pipe/socket, and returns the response to that pipe/socket, resulting task management response rerouting to correct SQ process
