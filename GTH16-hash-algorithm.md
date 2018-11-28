GTH16 (temporary working name) is an undocumented 16-bit hash algorithm used to calculate:
* the [address hash field](https://github.com/sybip/pyGT/wiki/Addressing#hash) from the first 9 bytes of a goTenna [address](https://github.com/sybip/pyGT/wiki/Addressing)
* the message hash ID (for mesh routing and delivery receipts) from the message header field

It is different from the CRC16-CCITT algorithm used in the Bluetooth API and the message content CRC. 
