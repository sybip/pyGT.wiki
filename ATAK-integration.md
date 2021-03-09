goTenna Mesh can be used to extend the ad-hoc networking range of the ATAK geospatial awareness application. This functionality is implemented via an ATAK plugin developed by BBN Technologies, using the proprietary goTenna SDK for Android.

The goTenna ATAK plugin is proprietary closed-source software, only available from US government and underground sources, however its formats and specifications are partially documented.

The [application ID](https://github.com/sybip/pyGT/wiki/Application-ID) of the ATAK plugin is `0xd8ff`

## Message envelope

All plugin messages are transmitted as SHOUT class messages with a TTL of 3 and the encryption flag set to 0 (cleartext). Due to using the goTenna SDK, the last two bytes of the message payload are used for the message CRC, resulting in a maximum payload size of 235 bytes.

## Message encryption

In general, the absence of an encryption flag in a message only indicates that the message does not use the native encryption functions of the goTenna SDK (based on [GTK256](https://github.com/sybip/pyGT/wiki/GTK256-algorithm)); however, the actual payloads may still be encrypted using application-defined ciphers and formats. 
This is certainly the case with the ATAK plugin, which can optionally encrypt the message payloads using a secret key pre-shared via QR codes. The cipher used is AES with a 256-bit key.

## Message formats

There are two known message types: PLI messages and chat messages. 
