GTH16 (temporary working name) is an undocumented 16-bit hash algorithm used to calculate:
* the [address hash field](https://github.com/sybip/pyGT/wiki/Addresses#hash) from the first 9 bytes of a goTenna [address](https://github.com/sybip/pyGT/wiki/Addresses)
* the message hash ID (for mesh routing and [delivery receipts](https://github.com/sybip/pyGT/wiki/Message-Acknowledgement-(ACK))) from the [message header field](https://github.com/sybip/pyGT/wiki/Messages#message-header-element)

It is different from the CRC16-CCITT algorithm used in the Bluetooth API and the message content CRC. 
