**NOTE: this page is about a proprietary item strictly specific to the [proprietary goTenna app](https://github.com/sybip/pyGT/wiki/goTenna-App); it is not required for development of original applications on the goTenna Mesh network, unless interoperability with the goTenna app is intended**

GTK256 (temporary working name) is an undocumented key derivation algorithm used by the goTenna app to generate a 256-bit key for symmetric encryption/decryption of the message content, using the undocumented encryption algorithm [GTE256](https://github.com/sybip/pyGT/wiki/GTE256-algorithm). 

It is believed to be based on an ECDH key agreement followed by a HMAC-SHA256 step.

The 16-bit field SeqNo0 of the [message header element](https://github.com/sybip/pyGT/wiki/Messages#message-header-element) is believed to have a role in encryption, possibly in the key derivation.
