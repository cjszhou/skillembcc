---
spec: UniPro
spec_version: "v1.8"
section: "8.14.1-8.14.2"
title: "8.14.1 Algorithm for Discovering the Test Feature Instances in a DUT (informative) ... 8.14.2 Configuration Primitives"
parent_sections: ["8 Transport Layer (L4)", "8.14 UniPro Test Feature"]
pdf_pages: "271-272"
printed_pages: "249-250"
has_tables: true
figures: []
---

# 8.14.1 Algorithm for Discovering the Test Feature Instances in a DUT (informative)

| Number of CPorts in the DUT | Minimum Number of Test Feature instances in the DUT | Minimum Number of CPorts Available for Testing |
|---|---|---|
| 1 | 1 | 1 |
| 2 or more | 2 | 2 |

The following algorithm may be used by the Tester to discover the testable CPorts in the DUT. Declare ConnectionMode as Enumeration of {CONNECTED, NO_CPORT, UNKNOWN}; Declare connectivity_matrix as Matrix of ConnectionMode[T_NumTestFeatures][T_NumCPorts]; for (tf_index = 0; tf_index < T_NumTestFeatures; tf_index++) { for (cport_id_value = 0; cport_id_value < T_NumCPorts; cport_id_value++) { request_primitive T_LM_SET.req(T_TstCPortID, cport_id_value, tf_index); receive_confirmation T_LM_SET.cnf_L(response); if (response == SUCCESS) { connectivity_matrix[tf_index][cport_id_value] = CONNECTED; } else if (response == (INVALID_MIB_ATTRIBUTE |
INVALID_MIB_ATTRIBUTE_VALUE |
LOCKED_MIB_ATTRIBUTE) { connectivity_matrix[tf_index][cport_id_value] = NO_CPORT; } else { connecitvity_matrix[tf_index][cport_id_value] = UNKNOWN; } } }

#### 8.14.2 Configuration Primitives

All Attributes defined for the Test Feature shall be accessible through the T_LM primitives defined in Section 8.9.1.
