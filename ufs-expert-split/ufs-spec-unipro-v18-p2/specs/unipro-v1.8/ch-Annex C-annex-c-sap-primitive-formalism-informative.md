---
spec: UniPro
spec_version: "v1.8"
section: "Annex C"
title: "Annex C SAP Primitive Formalism (informative)"
parent_sections: []
pdf_pages: "355-356"
printed_pages: "333-334"
has_tables: false
figures: ["139", "140"]
---

# Annex C SAP Primitive Formalism (informative)

This Specification uses the OSI protocol formalism developed in [ITUT01] and [ITUT02] to describe the UniPro protocol stack. However, a few additional concepts are needed to fully describe the UniPro stack and its behavior. Section 4.3 provides an overview of the SAP concept used by the UniPro stack. The following summary of the four classical Service Primitives is provided for convenience:
- The Request (.req) Service Primitive is used by a Service User to request a Service Provider
execute a particular action. The action may cause local and peer Device state changes.
- The Indication (.ind) Service Primitive is used by a Service Provider to indicate to a Service User
that a particular action was executed. The action may have been triggered remotely or locally.
- The Response (.rsp) Service Primitive is used by a Service User to carry out an action in response
to an Indication Service Primitive. The action may cause remote and local state changes.
- The Confirm (.cnf) Service Primitive is used by a Service Provider to signal that a particular
action was executed or to provide a response to a request. The action may have been triggered remotely or locally. In most cases, these Service Primitives relate to each other as shown in Figure 139. Device A Device B

![Figure 139 — Common Usage of SAP Primitives](images/fig-139.png)

**Figure 139 — Common Usage of SAP Primitives**

C.1

### C.1 Additional SAP Primitives

The Message Sequence Chart shown in Figure 139 is typical for certain types of transactions. However, there are situations where the relationship of a Response or Confirm Service Primitive to another Service Primitive or action is ambiguous as shown in Figure 140. In this example, it is not clear if a Confirm Service Primitive is the result of a local or remote action. A Response Service Primitive has the same ambiguity. Device A Device B

![Figure 140 — Ambiguous Usage of SAP Primitives](images/fig-140.png)

**Figure 140 — Ambiguous Usage of SAP Primitives**

The following additional Service Primitives are introduced to avoid this ambiguity:
- The Local Confirm (.cnf_L) Service Primitive is issued following a Request Service Primitive
directed at the local Device. Typically, a new Request Service Primitive cannot be issued before reception of a Local Confirm Service Primitive, thus regulating the rate of Messages sent between the Service User and local Service Provider.
- The Local Response (.rsp_L) Service Primitive is issued following an Indication Service Primitive
that was directed at the local Device. Typically, a new Indication Service Primitive cannot be issued before reception of a Local Response Service Primitive, thus regulating the rate of Messages sent between the Service User and local Service Provider. With the addition of these two new Service Primitives, the relationships between Service Primitives are modified as shown in Figure 141. The Response (.rsp) and Confirm (.cnf) Service Primitives are now reserved for Messages that result in a Message sent to a peer Device.
