The application ID (or appID) is a feature that enables the co-existence of multiple applications and groups on the goTenna network, without interference or cross-talk. 

It is implemented as a 16-bit number that acts as a filter, enabling a software application to selectively receive only messages from other copies of its own, and discard the rest. 

Technically, the appID is a part of the [10-byte user address](https://github.com/sybip/pyGT/wiki/Addresses), along with the GID and other fields. From a user experience perspective, it is usually managed behind the scenes as a constant and never shown to the end-user. 

Application IDs are centrally managed by goTenna Inc and assigned to application developers via cryptographic tokens named "App Token". As of August 2020, there is no official public registry of application IDs. 

### Known Application IDs
| App ID | Application | Notes |
| --- | --- | --- |
| 0x3fff | [goTenna app](https://github.com/sybip/pyGT/wiki/goTenna-App) | |
| 0xd8ff | ATAK goTenna plugin | |
