Messages are the payload of the goTenna Mesh network. 

## Message lifecycle 
Let Alice and Bob be two goTenna Mesh users. Alice (sender) sends a message to Bob (destination).
1. Alice composes a text message in the endpoint application running on smartphone, tablet or computer. 
1. The application encodes the message in a [standard format](#message-format) (that may include an encryption layer) and calculates and stores a [16-bit message hash ID](https://github.com/sybip/pyGT/wiki/GTH16-hash-algorithm) used to uniquely identify the message.
1. The application then uploads the message to Alice’s GTM device via [Bluetooth](https://github.com/sybip/pyGT/wiki/BLE-protocol) or USB/serial API. 
1. Alice’s GTM device transmits the message on the [long-range radio](https://github.com/sybip/pyGT/wiki/Radio-protocol).
1. Other devices in the radio reception range receive the message and check if destination address matches their own: **if yes**, they accept the message (see next step); however, **if not**, they may re-broadcast it according to the rules of the [mesh networking protocol](https://github.com/sybip/pyGT/wiki/Mesh-protocol), resulting in a multi-hop relay effect. 
1. Upon accepting the message, Bob’s GTM device recalculates the [16-bit message hash ID](https://github.com/sybip/pyGT/wiki/GTH16-hash-algorithm) and broadcasts a small [acknowledgement](https://github.com/sybip/pyGT/wiki/Message-Acknowledgement-(ACK)) packet (ACK) referencing that ID; *NOTE this occurs even if the endpoint device is unpaired at the time*
1. Bob’s GTM device passes the message to Bob’s endpoint application via the API.
1. The application decodes the text message (with optional decryption) and presents it to Bob. 
1. The ACK packet (from step 6) is similarly relayed (per step 5) until it reaches Alice’s GTM device.
1. Alice’s device passes the acknowledgement to Alice’s endpoint app via API.
1. Alice’s app marks the message as delivered based on the hash ID match and informs Alice. 

Not all types of messages follow the steps above exactly. For example, “shout” class messages don’t have a destination address and are displayed by all endpoints that can receive them; also since there's no destination address, shout messages do not return an ACK.

## Message class

The message class is an 8-bit number that specifies the message delivery method. It is included in each message (as the first byte of the mandatory DEST element) and determines the message structure in terms of mandatory elements as well as formats. 

Currently known message classes are:

| Name (pyGT) | Numeric | Definition | Notes |
| --- | --- | --- | --- |
| MSG_CLASS_P2P | 0 | Peer-to-peer (or point-to-point) |
| MSG_CLASS_GROUP | 1 | Multiparty (group) message |
| MSG_CLASS_SHOUT | 2 | Shout (non-relay broadcast) |
| MSG_CLASS_EMERG | 3 | Emergency (relay broadcast) |

## Message format

The message data is encoded using a nested TLV (type-length-value) scheme. The type and length fields are 1 byte each and the value is between 0-255 bytes. 

Example: 
```
T L V(len:10)           T L V(len:3)
| | |                   | | |
060a003fff555555555555aa0403ff0000
``` 
represents an element of type 6, length 10 (bytes) whose value is the binary string `003fff555555555555aa`, followed by a second element of type 4, length 3, value `ff0000`.

The [gtsnoop.py](https://github.com/sybip/pyGT/blob/master/gtsnoop.py) program can be used to examine the top level TLVs of message objects from Bluetooth traffic recordings. 

## Message elements

### Top level elements overview
The top level elements are generally application-independent and required for every message. Their presence and syntax are enforced by the GTM firmware, and any deviation from standard is likely to result in nondelivery. 

These are the top level elements that we know about:

| Name (pyGT) | Num | Definition | Format | Size | Use | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| MESG_TLV_DEST | 0x06 | Destination address | Fixed | 10 or 3 | R,T,I | 10-byte addr or 3-byte bcast, first byte is [message class](#message-class) |
| MESG_TLV_0x04 | 0x04 | Unknown | Fixed | 3 | R,T,I | unknown, reqd in some cases |
| MESG_TLV_DATA | 0x05 | Main section of message | Hybrid | max.255 | R,T,I | contains [header TLV](#message-header-element), followed by the content blob |
| MESG_TLV_HOPS | 0x20 | Rx'd msg hops count | Fixed | 2 | R | appended by device (from [SYNC packet](https://github.com/sybip/pyGT/wiki/Radio-protocol)) |
| MESG_TLV_DLR  | 0x21 | Rx Delivery report | Fixed | 3 | R | created by device (from [ACK packet](https://github.com/sybip/pyGT/wiki/Radio-protocol)) |
| MESG_TLV_TTL  | 0x22 | Tx Message TTL | Fixed | 1 | T | set by sender app, stripped by device |
| MESG_TLV_MXRX | 0x23 | Mesh metadata RX | Fixed | 17 | I | internal only |
| MESG_TLV_MXTX | 0x24 | Mesh metadata TX | Fixed | 21 | I | internal only |

(**R** = API Rx via OP_READMSG; **T** = API Tx via OP_SENDMSG; **I** = internal only)

Based on observations with firmware 1.1.8, these minimum requirements are enforced at firmware level (note that in all cases, DATA must contain a valid [header TLV](#message-header-element)):
* app-to-device: 
  * if class = P2P: `DEST + 0x04 + DATA + TTL`
  * if class = (SHOUT, GROUP, EMERG): `DEST + DATA + TTL`
* device-to-app:  
  * if class = P2P: `DEST + 0x04 + DATA + HOPS`
  * if class = (SHOUT, GROUP, EMERG): `DEST + DATA + HOPS`
  * if ACK: `DLR` only
* device-to-device ([radio protocol](https://github.com/sybip/pyGT/wiki/Radio-protocol)) uses slightly different data formats which are currently being documented

### Message header element
Is always present at the beginning of the top level DATA element, as a TLV field of type 0xfb, length 16 bytes (0x10) and a fixed format. 

The [GTH16 hash](https://github.com/sybip/pyGT/wiki/GTH16-hash-algorithm) of this element gives the message Hash ID, used in mesh routing and [ACK packets](https://github.com/sybip/pyGT/wiki/Message-Acknowledgement-(ACK)).
```
1 2               3       4   5
| |               |       |   |
cc0000ggggggggggggttttttttxxxxyy
```
1. Encryption indicator: 1 = content blob is encrypted using goTenna's [proprietary algorithm](https://github.com/sybip/pyGT/wiki/GTK256-algorithm); 0 = *all other cases*, including all non-goTenna encryption (AES etc)
1. Sender GID, rendered as a 64-bit int (top 16 bits always zero)
1. UNIX (Epoch) timestamp, a 32-bit int
1. SeqNo0 - a 16-bit number with no role in message routing (in the goTenna app, it has a role in message encryption, otherwise it's safe to leave zero)
1. SeqNo1 - an 8-bit number used in message hash calculation; specifically, this field is incremented before a message resend attempt in order to produce a different Hash ID and avoid the built-in duplicate message rejection mechanism of the mesh protocol, which is based on Hash ID matching. 

### Message content element
The message content element is the message's payload section. Positionally, it is the remainder of the DATA top level element past the end of the [message header](#message-header-element) TLV. The format/structure of the message content element is application-specific and indifferent from a routing perspective.

IMPORTANT: the message content is **not a TLV element**. While it may contain a TLV *structure* in some applications, it is not TLV-encoded *itself*. 

Example - position of the message content element inside the [DATA element](#mesg_tlv_data-element), shown here with its top-level TLV envelope. 
In this example, the content element is 5 bytes long and consists of the byte string `68656c6c6f`, or "hello" in ASCII. Note the absence of a TLV envelope. 
```
T L V(DATA)
| | |<------------------------------------------->|
0517fb100000001111111111115aaaaaaa00010168656c6c6f
    | | |<----------------------------->|<------->|
    T L V(HEAD)                         Content
```
#### Note about content blob formatting
As shown above, the message content blob, or payload, has no network-enforced format requirements. 
However, due to the limited diversity of third-party development in the goTenna space, some payload format patterns have naturally emerged:
- **RAW** - all 237 bytes can be used for payload
- **SDK** - max. 235 bytes of (unstructured) payload, followed by a CRC16 integrity code (used by most apps built on the goTenna proprietary SDK)
- **GTA** - [structured (TLV) format](https://github.com/sybip/pyGT/wiki/GTA-Message-Format) up to max, 235 bytes, followed by a CRC16 (used by the [goTenna App](https://github.com/sybip/pyGT/wiki/goTenna-App), and also some SDK-based apps); due to the mandatory fields and TLV overhead, the max. effective payload is 230 bytes (slightly less in most cases, due to some optional elements being included by default)

### MESG_TLV_DEST element
A 3-byte format address for broadcast messages or 10-byte address for [addressed messages](https://github.com/sybip/pyGT/wiki/Addresses):
```
1 2
| |
ccaaaa
```
```
1 2   3           4
| |   |           |
ccaaaaggggggggggggtt
```
1. Message Class
1. [Application ID](https://github.com/sybip/pyGT/wiki/Application-ID)
1. Destination GID
1. Destination Tag

### MESG_TLV_0x04 element
Unknown at the moment, possibly related to delivery acknowledgements. Values sighted in the wild are: `ff0000` (most frequent) and `000000`. 

### MESG_TLV_DATA element
A [message header](#message-header-element) element, TLV-encoded, followed by the [message content](#message-content-element) blob. 

### MESG_TLV_HOPS element
```
1 2
| |
xxyy
```
1. Number of hops the message took to reach us
1. Field `d` of (hidden) MXRX element - probably Data Channel RSSI

### MESG_TLV_DLR element
This is the only element of a [message acknowledgement object](https://github.com/sybip/pyGT/wiki/Message-Acknowledgement-(ACK)). It is not found in regular messages. 
```
1 2
| |
xxyyyy
```
1. Number of hops the message took to deliver
1. 16-bit message Hash ID

### MESG_TLV_TTL element
A single byte set by endpoint app, indicating the maximum number of hops allowed on the mesh network. 

### MESG_TLV_MXRX element
The "Mesh TLV RX" element is part of the internal message representation and contains information used in relaying. It is removed from messages prior to API and is therefore invisible to the user. Most of its fields are not well understood; the field names are based on GTM firmware logs, version 1.1.8 and proposed interpretations are based on ECHO whitepaper.

**IMPORTANT**: Unlike most data structures, the 16-bit fields in the MESG_TLV_MXRX element (also MESG_TLV_MXTX) are **little-endian**. 
```
1 2 3 4 5   6   7   8 9 a b   c d
| | | | |   |   |   | | | |   | |
aabbccddeeeeffffgggghhiijjkkkkllmm
```
| | Name | Definition | Size | Notes |
| --- | --- | --- |  --- | --- |
| 1 | TTL | | 8b | Initial TTL |
| 2 | TTL# | | 8b | TTL downcounter? |
| 3 | ackMsg | | 8b | ACK message |
| 4 | rxHop | | 8b | |
| 5 | msgIdHash | | 16b LE | message HashID |
| 6 | prevSdr | | 16b LE | previous Sender NodeID |
| 7 | currSdr | | 16b LE | current Sender NodeID |
| 8 | prFld | | 8b | pruned Flood indicator? |
| 9 | bdcst | | 8b | set to **1** in all observed cases |
| a | isCN | | 8b | is Critical Node? |
| b | tgtRcv | | 16b LE | **0xffff** in all observed cases |
| c | isPLI | | 8b | Position Location Information |
| d | (dChRSSI) | | 8b | Data Channel RSSI? |

### MESG_TLV_MXTX element
The "Mesh TLV TX" element is part of the internal message representation and contains information used in relaying. It is appended to messages by the GTM firmware after submission via API and is therefore invisible to the user. Most of its fields are not well understood; the field names are based on GTM firmware logs, version 1.1.8.
```
1 2 3 4 5   6   7   8 9 a b   c d e
| | | | |   |   |   | | | |   | | |
aabbccddeeeeffffgggghhiijjkkkkllmmxxxxxxxx
```
| | Name | Definition | Size | Notes |
| --- | --- | --- |  --- | --- |
| 1-c | | same as RX above |
| d | method | | 8b | |
| e | unnamed | unknown | 32b |  |

## Advanced examples
* [Dissection of a real goTenna message](https://github.com/sybip/pyGT/wiki/Examples#dissection-of-a-real-gotenna-message)
* [Instant Gratification Sample Code](https://gist.github.com/sybip/e64c97f3ee46ee3c534fd4aeeacced08) - send a goTenna message in 30 seconds, 110 lines of code
* [Instant Gratification Sample Code](https://gist.github.com/sybip/81355ecb359eef441aa69eb231863e9e), **2021 edition** - *same same but* in just **60 lines of code**