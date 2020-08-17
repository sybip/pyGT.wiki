The application ID (or appID) is a feature that enables the co-existence of multiple applications and groups on the goTenna network, without interference or cross-talk. 

It is implemented as a 16-bit number included in each message (in the mandatory [MESG_TLV_DEST](https://github.com/sybip/pyGT/wiki/Messages#mesg_tlv_dest-element) element), that acts as a filter, enabling a software application to selectively receive only messages from other copies of its own, and discard the rest. 

The appID is a part of the [10-byte user address](https://github.com/sybip/pyGT/wiki/Addresses), along with the GID and other fields, and is usually programmed into the GTM device via the OP_SET_GID command. A separate OP_SET_APP command is also available. 

Application IDs are centrally managed by goTenna Inc and assigned to application developers via cryptographic tokens named "App Token". As of August 2020, there is no official public registry of application IDs. 

### Known Application IDs
| App ID | Application | Notes |
| --- | --- | --- |
| 0x3fff | [goTenna app](https://github.com/sybip/pyGT/wiki/goTenna-App) | |
| 0xd8ff | ATAK goTenna plugin | |
