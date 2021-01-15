goTenna Mesh (GTM) is a miniature UHF radio transceiver with [ad-hoc mesh networking](https://github.com/sybip/pyGT/wiki/Mesh-protocol) capabilities, providing a peer-to-peer text messaging service similar to two-way paging, but without any central infrastructure. The GTM device itself has a headless design and is intended to be operated from a mobile phone, tablet or computer connected via [Bluetooth LE](https://github.com/sybip/pyGT/wiki/BLE-protocol). No Internet or cellular connection are required.

The manufacturer publishes a [simple app for iOS and Android](https://github.com/sybip/pyGT/wiki/goTenna-App) and an SDK for developers. Some third-party [applications](https://github.com/sybip/pyGT/wiki/Application-ID#known-application-ids) based on the SDK are already available, and more are in development. 

The [hardware](https://github.com/sybip/pyGT/wiki/GTM-Hardware), firmware, [protocols](https://github.com/sybip/pyGT/wiki/Radio-Protocol), [endpoint app](https://github.com/sybip/pyGT/wiki/goTenna-App) and SDK are all proprietary closed-source and most technical documentation is NDA-walled.

[This project](https://github.com/sybip/pyGT) attempts to [collect](https://github.com/sybip/pyGT/wiki/Resources), organize and develop open-source information, code and resources with the goal of enabling fully transparent open-source development on the goTenna platform without relying on any restricted components. 

### NEW open-source firmware project
The [gtm-lab playground](https://github.com/sybip/gtm-lab) was launched in 2021 to develop an alternative, open-source implementation of the [goTenna Mesh radio protocols](https://github.com/sybip/pyGT/wiki/Radio-Protocol) on generic ESP32 + RFM9x hardware.

### IMPORTANT NOTICE 
02/02/2019 The goTenna Mesh [serial console](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console) feature has been quietly removed from Mesh firmware version 1.1.12. Users requiring this feature are advised to use version 1.1.8. [Read more](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console).
___
Any suggestions, corrections or contributions, please use the [issues](https://github.com/sybip/pyGT/issues) section, or bitmessage to [sybip](https://github.com/sybip) at BM-2cW2P5qmucxH4jWP2JEyqKA12VhTJibUXL. 