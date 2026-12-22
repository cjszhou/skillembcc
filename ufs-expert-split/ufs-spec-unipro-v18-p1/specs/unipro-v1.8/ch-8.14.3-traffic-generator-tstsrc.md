---
spec: UniPro
spec_version: "v1.8"
section: "8.14.3"
title: "8.14.3 Traffic Generator (TstSrc)"
parent_sections: ["8 Transport Layer (L4)", "8.14 UniPro Test Feature"]
pdf_pages: "272-275"
printed_pages: "250-253"
has_tables: true
figures: ["94"]
---

# 8.14.3 Traffic Generator (TstSrc)


##### 8.14.3.1 Activation

TstSrc shall be activated and start generating Messages via an Attribute called T_TstSrcOn, which shall take two values only, either TRUE or FALSE. If T_TstSrcOn is FALSE, then TstSrc shall be deactivated and does not generate any Messages. If T_TstSrcOn is TRUE, TstSrc is active and shall generate Messages. TstSrc shall use T_CO_DATA.req with the EOM parameter set to TRUE for transmitting entire Messages. When a Message is being transmitted, the TstSrc shall wait for the corresponding T_CO_DATA.cnf_L Service Primitive. TstSrc shall be deactivated if any of the following conditions occurs:
- T_TstSrcOn is set to FALSE.
- TstSrc is configured to generate a finite number of Messages (see Section 8.14.3.2) and that
number of Messages has been generated.

##### 8.14.3.2 Number of Generated Messages

TstSrc shall be configured to generate either a finite or infinite stream of Messages via an Attribute called T_TstSrcMessageCount. If T_TstSrcMessageCount is set to zero, then TstSrc shall generate an infinite stream of Messages. Otherwise, TstSrc shall generate a number of Messages equal to the non-zero value assigned to T_TstSrcMessageCount. After generating that number of Messages, TstSrc shall turn itself off by setting T_TstSrcOn to FALSE.

##### 8.14.3.3 Message Length

The length of the generated Messages by TstSrc shall be configured via an Attribute called T_TstSrcMessageSize, which shall be able to hold any value in the range 1 to 65535, inclusively. TstSrc shall generate Messages with a length in bytes equal to the value of this Attribute.

##### 8.14.3.4 Byte Pattern

TstSrc generates a byte stream which is used to fill Messages according to the pattern specified in T_TstSrcPattern. Currently, the Test Feature specification only defines one pattern for the generated traffic which is sawtooth pattern. The following rules shall apply for the sawtooth pattern:
- The first byte in the pattern shall have a zero value.
- The byte pattern is unique and endless as long as TstSrc is activated, i.e. the pattern shall start at
the first byte of the first generated Message and it crosses the boundaries of the generated Messages. The pattern shall be reset whenever TstSrc is re-activated, i.e. by setting T_TstSrcOn to TRUE.
- TstSrc shall add T_TstSrcIncrement to the value of each subsequent byte in the pattern and shall
roll-over at the maximum value, which is set to 255.

##### 8.14.3.5 Inter-Message Gap

TstSrc, as long as it is on, shall introduce gap delays between consecutive Messages equal to the value, in microseconds, in T_TstSrcInterMessageGap. The gap delay is measured from T_CO_DATA.cnf_L to the next T_CO_DATA.req. Figure 94 shows an example in which TstSrc is configured to transmit two Messages

![Figure 94 — Inter-Message Gap Example](images/fig-94.png)

**Figure 94 — Inter-Message Gap Example**

TstSrc shall only insert the gap delay between two Messages. As a result, TstSrc does not precede the first Message with a gap delay and does not succeed the last Message with a gap delay.

##### 8.14.3.6 Summary of the General Test Feature and TstSrc Attributes

At reset, a settable Attribute shall be reset to its corresponding static value, if one exists, or to its Reset Value otherwise. See Section 9 for more details.


**Table 88 — TstSrc (settable, gettable) Attributes**
| Attribute | Attribute ID | Description | Type | Units | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| T_TstSrcOn | 0x4081 | Message generation state | Boolean | – | FALSE=0 TRUE=1 | FALSE=0 | FALSE |
| T_TstSrcPattern | 0x4082 | Pattern used for Message generation | Enum | – | Sawtooth=0 |  | Sawtooth |
| T_TstSrcIncrement | 0x4083 | The increment value between two consecutive bytes | Integer | – | 0 to 255 |  | 1 |
| T_TstSrcMessageSize | 0x4084 | The size of each generated Message | Integer | Byte | 1 to 65535 |  | 256 |
| T_TstSrcMessageCount | 0x4085 | The number of Messages generated (Non-zero: finite Message stream, zero: infinite Message stream) | Integer | Message | 0 to 65535 |  | 256 |
| T_TstSrcInterMessageGap | 0x4086 | If non-zero, the gap time between two Messages The actual duration of the timeout period shall be the value set in the Attribute ±10% | Integer | µs | 0 to 65535 |  | 0 |



**Table 89 — General Test Feature (settable, gettable) Attributes**
| Attribute | Attribute ID | Description | Type | Units | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| T_TstCPortID | 0x4080 | The ID of the CPort under test | Integer | – | 0 to T_MaxCPortID |  | Any |

252
