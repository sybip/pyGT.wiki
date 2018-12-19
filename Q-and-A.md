Technically not an FAQ, as most questions here have a frequency of exactly 1. This list is intended to supplement the official [goTenna FAQ](https://www.gotenna.com/pages/faqs-gotenna-mesh). 

### How do I turn on the goTenna Mesh?
Hold SW1 pressed for 1 second.

### How do I turn off the goTenna Mesh?
Hold SW1 pressed for 4 seconds.

### How do I ensure that the goTenna Mesh is turned on, blindly and irrespective of its current state?
Hold SW1 pressed for 2 seconds. This will turn the device on from an OFF state and will have no effect in an ON state. 

## Troubleshooting

### Fast blinking red light when plugged into USB power
It means the internal battery is disconnected or damaged. From experience, the GTM can power on and operate without a battery, on external power alone. 

### Fast blinking white light when powered on, device not pairing
It indicates that a firmware update did not complete correctly, resulting in an incompatible combination of firmware modules. The [serial console](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console) logs will usually contain relevant information. 

Example:
```
[121399-1761, NRF, INFO] NRF52 DFU complete, checking version
[121399-000, NRF, INFO] NRF52 forcing bootloader
[122049-650, NRF, INFO] NRF52 checking version
[122051-002, NRF, ERROR] NRF52 version mismatch: Want 0xb9 got 0x81
[122051-000, NRF, WARN] NRF52 firmware bad, forcing DFU
```
In this case, the NRF52 (Bluetooth chip) firmware is the wrong version and needs to be reinstalled using the NRF toolbox app. 
