goTenna Mesh (GTM) is a miniature UHF radio transceiver with [ad-hoc mesh networking](https://github.com/sybip/pyGT/wiki/Mesh-protocol) capabilities, providing a peer-to-peer text messaging service similar to two-way paging, but without any central infrastructure. The GTM device itself has a headless design and is intended to be operated from a mobile phone, tablet or computer connected via [Bluetooth LE](https://github.com/sybip/pyGT/wiki/BLE-protocol). No Internet or cellular connection are required.

The manufacturer publishes a [simple app for iOS and Android](https://github.com/sybip/pyGT/wiki/goTenna-App). Until recently, a binary-only SDK was also available for app development, however it has been [officially discontinued in November 2022](https://community.gotennamesh.com/t/gotenna-mesh-sdk-update/8664). Some third-party [applications](https://github.com/sybip/pyGT/wiki/Application-ID#known-application-ids) based on the SDK are available.

The [hardware](https://github.com/sybip/pyGT/wiki/GTM-Hardware), firmware, [protocols](https://github.com/sybip/pyGT/wiki/Radio-Protocol), [endpoint app](https://github.com/sybip/pyGT/wiki/goTenna-App) and SDK are all proprietary closed-source and most technical documentation is NDA-walled.

[The pyGT project](https://github.com/sybip/pyGT) attempts to [collect](https://github.com/sybip/pyGT/wiki/Resources), organize and develop open-source information, code and resources with the goal of enabling fully transparent open-source development on the goTenna platform without relying on any restricted, or restrict**able** components. 

## Contents

| Topic | Information | Code | More info |
|---|---|---|---|
| **INTERNAL** |
| Bluetooth interface | [BLE protocol](https://github.com/sybip/pyGT/wiki/BLE-protocol) | [`gtdevice.py`](https://github.com/sybip/pyGT/blob/master/gtdevice.py)<br />[gtm-lab gtmBLE](https://github.com/sybip/gtm-lab) | |
| API commands | [GTM API Commands](https://github.com/sybip/pyGT/wiki/GTM-API-Commands) | [`gtdefs.py`](https://github.com/sybip/pyGT/blob/master/gtdefs.py) | |
| Radio protocol | [Radio Protocol](https://github.com/sybip/pyGT/wiki/Radio-Protocol) | [`gtairobj.py`](https://github.com/sybip/pyGT/blob/master/gtairobj.py)<br />[gtm-lab project](https://github.com/sybip/gtm-lab) | |
| Mesh protocol | [Mesh Protocol](https://github.com/sybip/pyGT/wiki/Mesh-protocol) | [gtm-lab project](https://github.com/sybip/gtm-lab) | |
| Addressing, GID etc | [Addresses](https://github.com/sybip/pyGT/wiki/Addresses) | | |
| Data formats | [Messages](https://github.com/sybip/pyGT/wiki/Messages)<br />[Message ACKs](https://github.com/sybip/pyGT/wiki/Message-Acknowledgement-(ACK))<br />[GTH16 Hash Algorithm](https://github.com/sybip/pyGT/wiki/GTH16-hash-algorithm) | [`gtapiobj.py`](https://github.com/sybip/pyGT/blob/master/gtapiobj.py)<br />[`pygth16.py`](https://github.com/sybip/pyGT/blob/master/pygth16.py) | |
| Hardware | [GTM Hardware](https://github.com/sybip/pyGT/wiki/GTM-Hardware) | - | |
| Serial console | [GTM Serial Console](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console) | - | |
| **EXTERNAL** |
| goTenna App (GTA) | [goTenna App](https://github.com/sybip/pyGT/wiki/goTenna-App) | - | |
| GTA data formats | [GTA Message Format](https://github.com/sybip/pyGT/wiki/GTA-Message-Format)<br />[GTK256 algorithm](https://github.com/sybip/pyGT/wiki/GTK256-algorithm) | [`compatGTA.py`](https://github.com/sybip/pyGT/blob/master/compatGTA.py) | |
| ATAK plugin | [ATAK integration](https://github.com/sybip/pyGT/wiki/ATAK-integration) | [`compatTAK.py`](https://github.com/sybip/pyGT/blob/master/compatTAK.py) | |

### NEW open-source firmware project
The [gtm-lab playground](https://github.com/sybip/gtm-lab) was launched in 2021 to develop an alternative, open-source implementation of the [goTenna Mesh radio protocols](https://github.com/sybip/pyGT/wiki/Radio-Protocol) on generic ESP32 + RFM9x hardware.

### IMPORTANT NOTICE 
2019-02-02 The goTenna Mesh [serial console](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console) feature has been quietly removed from Mesh firmware version 1.1.12. Users requiring this feature are advised to use version 1.1.8. [Read more](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console).
___
Any suggestions, corrections or contributions, please use the [issues](https://github.com/sybip/pyGT/issues) section, or bitmessage to [sybip](https://github.com/sybip) at BM-2cW2P5qmucxH4jWP2JEyqKA12VhTJibUXL. 