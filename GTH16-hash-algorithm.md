## Overview
GTH16 (temporary working name) is an undocumented 16-bit hash algorithm used to calculate:
* the [address hash field](https://github.com/sybip/pyGT/wiki/Addresses#hash) from the first 9 bytes of a goTenna [address](https://github.com/sybip/pyGT/wiki/Addresses)
* the message hash ID (for mesh routing and [delivery acknowledgements](https://github.com/sybip/pyGT/wiki/Message-Acknowledgement-(ACK))) from the [message header element](https://github.com/sybip/pyGT/wiki/Messages#message-header-element)

NOTE: It is different from the CRC16-CCITT algorithm used in the Bluetooth API and the message content CRC. 

## Description
GTH16 is based on a 32-bit Park-Miller generator with the following parameters:
* seed = 0xaa
* multiplier = 48271
* increment = 1
* modulus = 2^31-1 (0x7FFFFFFF)

Each round of the generator's output is XORed onto a 32-bit register. 
To generate the 16-bit hash, the two halves of the register's 32-bit value are XORed together in the final step.
