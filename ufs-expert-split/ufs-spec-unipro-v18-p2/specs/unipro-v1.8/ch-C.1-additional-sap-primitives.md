---
spec: UniPro
spec_version: "v1.8"
section: "C.1"
title: "C.1 Additional SAP Primitives"
parent_sections: ["Annex C SAP Primitive Formalism (informative)"]
pdf_pages: "356-359"
printed_pages: "334-337"
has_tables: false
figures: ["140", "141"]
---

# C.1 Additional SAP Primitives

The Message Sequence Chart shown in Figure 139 is typical for certain types of transactions. However, there are situations where the relationship of a Response or Confirm Service Primitive to another Service Primitive or action is ambiguous as shown in Figure 140. In this example, it is not clear if a Confirm Service Primitive is the result of a local or remote action. A Response Service Primitive has the same ambiguity. Device A Device B

![Figure 140 — Ambiguous Usage of SAP Primitives](images/fig-140.png)

**Figure 140 — Ambiguous Usage of SAP Primitives**

The following additional Service Primitives are introduced to avoid this ambiguity:
- The Local Confirm (.cnf_L) Service Primitive is issued following a Request Service Primitive
directed at the local Device. Typically, a new Request Service Primitive cannot be issued before reception of a Local Confirm Service Primitive, thus regulating the rate of Messages sent between the Service User and local Service Provider.
- The Local Response (.rsp_L) Service Primitive is issued following an Indication Service Primitive
that was directed at the local Device. Typically, a new Indication Service Primitive cannot be issued before reception of a Local Response Service Primitive, thus regulating the rate of Messages sent between the Service User and local Service Provider. With the addition of these two new Service Primitives, the relationships between Service Primitives are modified as shown in Figure 141. The Response (.rsp) and Confirm (.cnf) Service Primitives are now reserved for Messages that result in a Message sent to a peer Device.
Device A Device B

![Figure 141 — Usage of the Local SAP Primitives](images/fig-141.png)

**Figure 141 — Usage of the Local SAP Primitives**

This page intentionally left blank.
