## Dissection of a real goTenna message

In this example, we will parse a real goTenna mesh network message using the knowledge, concepts and formats from the [Messages](https://github.com/sybip/pyGT/wiki/Messages) page (READ IT FIRST). 

Some informative commentary will be included in blockquote, for example:
> Help, I'm trapped in a GitHub comment factory!

### Start here
Take an encoded message object in network format:
`060a003fff555555555555000403ff0000051efb100100005444444444445c1111110012012e32425b5f29fec88feabcee200201e4`

Start reading the TLV [elements](https://github.com/sybip/pyGT/wiki/Messages#message-elements) from the beginning of the string.
> Remember, first byte is T(ype), second byte L(ength), then next L bytes are the V(alue):

### First TLV element
```
T=06 (MESG_TLV_DEST)
L=0a (10 bytes)
V=003fff55555555555500
  | |   |           |
  1 2   3           4
```
| Item | Name | Value | Notes |
| --- | --- | --- | --- |
| 1 | Class | 0x00 | CLASS_P2P |
| 2 | AppID | 0x3fff | [goTenna app](https://github.com/sybip/pyGT/wiki/goTenna-App) |
| 3 | DestGID | 55:55:55:55:55:55 | Destination GID (9382 4992 2368 85) |
| 4 | DestTag | 0x00 | No extra tag |

> This is the [message destination](https://github.com/sybip/pyGT/wiki/Messages#mesg_tlv_dest-element) element, usually the first top-level element of a message. It tells us WHO the message is addressed to, but also, very importantly, HOW: the message Class and App ID, which will inform our further processing of the message. In our case, we have a [point-to-point class](https://github.com/sybip/pyGT/wiki/Messages#message-class) message formatted for the [goTenna app](https://github.com/sybip/pyGT/wiki/goTenna-App).

### Second TLV element
```
T=04 (MESG_TLV_0x04) - Unknown element 0x04
L=03 (3 bytes)
V=ff0000 
```
> I don’t know [what this is](https://github.com/sybip/pyGT/wiki/Messages#mesg_tlv_0x04-element), but seems safe to ignore

### Third TLV element
```
T=05 (MESG_TLV_DATA)
L=1e (30 bytes)
V=fb100100005444444444445c1111110012012e32425b5f29fec88feabcee
  | | |<----------------------------->|<--------------------->
  T L V                               Content
```
> This is the [DATA element](https://github.com/sybip/pyGT/wiki/Messages#mesg_tlv_data-element), containing the message [header](https://github.com/sybip/pyGT/wiki/Messages#message-header-element) and content. I will read the header element first, then I’ll know that what’s left is the content blob
```
T=fb (MSGB_TLV_HEAD)
L=10 (16 bytes)
V=0100005444444444445c111111001201
  | |               |       |   |
  1 2               3       4   5
```
| Item | Name | Value | Notes |
| --- | --- | --- | --- |
| 1 | Encryption | 0x01 | Content is encrypted |
| 2 | FromGID | (0000) 54:44:44:44:44:44 | Sender GID (9265 2179 8339 24), in 64-bit format |
| 3 | Timestamp | 0x5c111111 | 2018-12-12 13:45:53 |
| 4 | SeqNo0 | 0x0012 | |
| 5 | SeqNo1 | 0x01 | |

The content blob is:
```
C=2e32425b5f29fec88feabcee
```
> We know, from the AppID and Encryption fields, that the content blob is encrypted with [goTenna app](https://github.com/sybip/pyGT/wiki/goTenna-App)'s proprietary [algorithm](https://github.com/sybip/pyGT/wiki/GTE256-algorithm). The decryption of the blob is outside the scope of this exercise, however, some out-of-band analysis is possible based on its length and knowledge of the [goTenna app content formats](https://github.com/sybip/pyGT/wiki/GTA-Message-Formats).

### Fourth (and last) TLV element
```
T=20 (MESG_TLV_HOPS)
L=02 (2 bytes)
V=01e4
  | |
  1 2
```
| Item | Name | Value | Notes |
| --- | --- | --- | --- |
| 1 | Hops | 0x01 | Direct delivery |
| 2 | dChRSSI | 0xe4 | -28dBm |

> This is the [HOPS element](https://github.com/sybip/pyGT/wiki/Messages#mesg_tlv_hops-element), it indicates the number of [hops](https://github.com/sybip/pyGT/wiki/Mesh-protocol#hops) in the network path from source to destination and is usually the last element of an inbound message. In our case, the message was a direct delivery, no relaying involved. 

> We have reached the end of message cleanly, with no short reads nor extra bytes. This provides some assurance that the parsing was correct. 

### All message fields
| Field | Value |
| --- | --- |
| Msg Class | point-to-point |
| App ID | goTenna App |
| From GID | 9265 2179 8339 24 |
| Dest GID | 9382 4992 2368 85 |
| Dest Tag | 0 |
| Date-Time | 2018-12-12 13:45:53 |
| Hops | Direct |
| RSSI | -28dBm (STRONG) |
| SeqNo0,1 | 0x0012, 0x01 |
| Encrypted | Yes |
| Content | 12 bytes ciphertext |

> Out-of-band information:
> 1. The presence of a HOPS element indicates that message is being **received**, and the message top-level structure `DEST + 0x04 + DATA + HOPS` identifies the message direction as **device-to-app**, probably the result of the OP_READMSG API command. 
> 2. Although the message content is encrypted, an analyst with knowledge of the goTenna app's content formats would easily identify the message, based on **content length alone**, as likely a PING message, making the decryption effort unnecessary. 
