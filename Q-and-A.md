Technically not an FAQ, as most questions here have a frequency of exactly 1. This list is intended to supplement the official [goTenna FAQ](https://www.gotenna.com/pages/faqs-gotenna-mesh). 

## Protocols and formats

### What is the acceptable message charset?
In the protocol, the full 8-bit range is supported without restriction, however the goTenna app can only display ASCII-printable characters. 

### What is the maximum message (body text) length?
In the goTenna app, the message text is limited to 160 characters. However, this limit is only enforced in the app message editing field, which stops accepting input beyond 160 characters. The app is capable to receive longer messages, up to the hard limits of the protocol (230 characters, see below). 

### (cont) OK, then what's the protocol limit for the message body text?
Each TLV-encoded element is limited to 255 bytes due to TLV encoding limitation. The limiting factor in the message body length is the capacity of the [DATA element](https://github.com/sybip/pyGT/wiki/Messages#mesg_tlv_data-element), of which the message body is part of. 

The maximum size of the DATA element is **255 bytes**. Out of these, 18 (16 + 2) bytes are used by the mandatory HEAD element and its TLV header. This limits the content blob to **237 bytes**. 

In the goTenna ecosystem, including the SDK and the goTenna app, the last two bytes of the content blob are reserved for the 16-bit content CRC. This further limits the payload space to **235 bytes**, which is consistent with the goTenna SDK literature:

> 235 byte maximum payload size for all transmission types

Lastly, if the message is addressed to the [goTenna app](https://github.com/sybip/pyGT/wiki/GTA-Message-Format), some additional overheads occur: 
* [content-type TLV](https://github.com/sybip/pyGT/wiki/GTA-Message-Format#msgb_tlv_type-element): 3 bytes (min)
* [body text TLV](https://github.com/sybip/pyGT/wiki/GTA-Message-Format#msgb_tlv_text) header: 2 bytes

Total **overhead: 5 bytes**, further limiting the size of the message body text to **230 bytes**, or characters. This has been tested and confirmed with GTA version 5.0.2, firmware 1.1.8.

### (cont) Right, so is the maximum text payload of a goTenna message 237 characters? 
At a minimum, yes, however keep in mind that these are **8-bit** bytes while the ASCII printable subset uses only **7 bits**. Using a 7-to-8 bit packing algorithm (like in GSM SMS), the text capacity can be easily increased to **270 characters** per message for messages using ASCII only. Alternatively, by using a small string compression method like the [Antirez SMAZ](https://github.com/antirez/smaz) or the [Serval SMAC](https://github.com/servalproject/smac), an effective text capacity of up to **320 characters** per message is possible (which is, incidentally, double the official capacity of the app)

## Device operation

### How do I turn on the goTenna Mesh?
Hold SW1 pressed for 1 second.

### How do I turn off the goTenna Mesh?
Hold SW1 pressed for 4 seconds.

### How do I ensure that the goTenna Mesh is turned on, blindly and irrespective of its current state?
Hold SW1 pressed for 2 seconds. This will turn the device on from an OFF state and will have no effect in an ON state. 

## Troubleshooting

### Fast blinking red light when plugged into USB power
It means the internal battery is disconnected or damaged. 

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

### USB serial console not working
Check your firmware version. The [serial console](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console) feature has been removed from Mesh firmware version 1.1.12. Last known working version is 1.1.8. [Read more](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console).