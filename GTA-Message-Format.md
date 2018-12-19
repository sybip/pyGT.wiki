**NOTE: this page is about a proprietary item strictly specific to the [proprietary goTenna app](https://github.com/sybip/pyGT/wiki/goTenna-App); it is not required for development of original applications on the goTenna Mesh network, unless interoperability with the goTenna app is intended**

As outlined in the [Message Elements](https://github.com/sybip/pyGT/wiki/Messages#message-content-element) section, the message content blob is the payload section of the message object. The actual content and formatting of this element are application-specific and not enforced by the mesh firmware rules. 

In the goTenna App, the message content blob has a nested TLV structure followed by a 16-bit CRC calculated using the CRC16-CCITT algorithm. The CRC serves, in addition to general integrity verification, to validate the outcome of a content decryption attempt. 

Example:
```
0102313403055359...063e7d
| | |   | | |        |
T L V   T L V   ...  CRC
```

### Content elements overview
These are the goTenna content elements that we know so far:

| Name (pyGT) | Num | Definition | Format | Size | Context | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| MSGB_TLV_TYPE | 0x01 | Content type | string | 1-3 | ALL | string of a number |
| MSGB_TLV_NICK | 0x03 | Sender nickname | string | var | 0 |
| MSGB_TLV_TEXT | 0x04 | Message text | string | var | 0 |
| MSGB_TLV_GDST | 0x05 | Destination GID in group msgs | 64-bit int | 8 | 4 |
| MSGB_TLV_LCTN | 0x06 | Location object | TLV | var | 2, | |
| MSGB_TLV_GGID | 0x0b | New Group GID | 64-bit int | 8 | 5 | |
| MSGB_TLV_GLST | 0x0c | New Group member list | array | var | 5 | |
| MSGB_TLV_GKEY | 0x0d | New Group shared key | string | 32 | 5 | 256-bit key |
| MSGB_TLV_PUBK | 0xfc | EC public key | string | 49 | 14, 15 | compressed format |

### MSGB_TLV_TYPE element
Usually the first element in the blob, it indicates the content type of the message and appears to be the only mandatory element. 
The format of the field appears to be a *numeral formatted as a decimal string*, for example the value `14` would be formatted as `0x3134` rather than `0x0e` as one might expect. 

Here are some content types observed in the wild:

| Name (pyGT) | Num | Definition |
| --- | --- | --- |
| TYPE_TEXT | 0 | Plain text - the default and most common type |
| TYPE_TEXT_LCTN | 1 | Text message with location attached |
| TYPE_LCTN_RES | 2 | Location response |
| TYPE_LCTN_REQ | 3 | Location request |
| TYPE_TEXT_LREQ | 4 | Text message with location request |
| TYPE_GROUP_KEY | 5 | Group setup information: GID, KEY and members |
| TYPE_PING | 7 | ping report (no action reqd, GTM unit replies) |
| TYPE_PUBK_REQ | 14 | public key exchange request |
| TYPE_PUBK_RES | 15 | public key exchange response |

### MSGB_TLV_NICK
An informational text field that is displayed alongside the sender GID as a “sender nickname”. In the goTenna app, it is set automatically to the initials of the user’s configured name and cannot be changed. 

### MSGB_TLV_TEXT
The message body text. 

### MSGB_TLV_GDST
Indicates an individual destination GID in some group messages - for example, a location request made to another member of the group, posted in the group chat. 

### MSGB_TLV_LCTN 
A GPS location element, with a nested TLV format. 

### MSGB_TLV_GGID, MSGB_TLV_GLST, MSGB_TLV_GKEY
These 3 elements appear together in TYPE_GROUP_KEY messages, sent by the creator of a multiparty chat group to the intended group members and comprise the bootstrap settings of the group:
* **MSGB_TLV_GGID** is the new group GID, in 64-bit format (top 16 bits always zero)
* **MSGB_TLV_GLST** is the group member list
* **MSGB_TLV_GKEY** is the 256-bit group shared secret key

### MSGB_TLV_PUBK
An elliptic curve SECP384R1 public key in compressed point format, usually transmitted as part of a key exchange. 

### Common combinations of elements
| Description | Type | Elements | Encrypted |
| --- | --- | --- | --- |
| Shout, Emergency | TYPE_TEXT | TYPE + NICK + TEXT | N |
| Direct messages | TYPE_TEXT | TYPE + NICK + TEXT | Y |
| Key request | TYPE_PUBK_REQ | TYPE + NICK + PUBK | N |
| Key response | TYPE_PUBK_RES | TYPE + NICK + PUBK | N |
