The application ID (or appID) is a feature that enables the co-existence of multiple applications and groups on the goTenna network, without interference or cross-talk. 

It is implemented as a 16-bit number included in each message (in the mandatory [MESG_TLV_DEST](https://github.com/sybip/pyGT/wiki/Messages#mesg_tlv_dest-element) element), that acts as a filter, enabling a software application to selectively receive only messages from other copies of its own, and discard the rest. 

The appID is a part of the [10-byte user address](https://github.com/sybip/pyGT/wiki/Addresses), along with the GID, class and tag fields, and is usually programmed into the GTM device via the OP_SET_GID [command](https://github.com/sybip/pyGT/wiki/GTM-API-Commands). A separate OP_SET_APP command is also available. 

Application IDs are centrally managed by goTenna Inc and assigned to application developers via encrypted tokens named "App Token" used in conjunction with their proprietary SDK. Applications using pyGT or other free open-source libraries **do not require a goTenna App Token**.

As of August 2020, there is no official public registry of application IDs. Here are some that we know of. 

### Known Application IDs
| App ID | Application | Notes |
| --- | --- | --- |
| **0x3fff** | [goTenna app](https://github.com/sybip/pyGT/wiki/goTenna-App) | |
| **0x7357** | [test network](https://community.gotennamesh.com/t/testnet-application-id/7501), free public access* | |
| 0xd8ff | [ATAK](https://github.com/deptofdefense/AndroidTacticalAssaultKit-CIV) goTenna-Consumer plugin | [more info](https://github.com/sybip/pyGT/wiki/ATAK-integration) |
| 0x3ad6 | [txTenna](https://github.com/MuleTools/txTenna) binary release | |
| 0x99ad | [glider.link app](https://glider.link/) | |

 *testnet app token: EQwBU0pXFANDAkUHBAhdRRAGB1BDDlgOAEJfAF5eBAdeVgcIBQRbAQwJUVdcVBJT