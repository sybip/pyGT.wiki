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
| MSGB_TLV_GPOS | 0x06 | Geoposition object | TLV | var | 2, | |
| MSGB_TLV_GGID | 0x0b | New Group GID | 64-bit int | 8 | 5 | |
| MSGB_TLV_GLST | 0x0c | New Group member list | array | var | 5 | |
| MSGB_TLV_GKEY | 0x0d | New Group shared key | string | 32 | 5 | 256-bit key |
| MSGB_TLV_PUBK | 0xfc | EC public key | string | 49 | 14, 15 | compressed format |

### MSGB_TLV_TYPE element
Indicates the content type of the message and appears to be the only mandatory element. 
The format of the field appears to be a *numeral formatted as a decimal string*, for example the value `14` would be formatted as `0x3134` rather than `0x0e` as one might expect. 
