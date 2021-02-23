The complete internal representation of a goTenna address is 12 bytes long and contains 5 elements: 
```
1  2    3                 4  5
|  |    |                 |  |
00 3fff 55:55:55:55:55:55 aa 58e4
```
1. an 8-bit **Class ID**,
1. a 16-bit **App ID**, 
1. a 6-byte **GID**, 
1. an 8-bit **Tag** and 
1. a 16-bit **Hash**. 

Most functions and data structures, however, use shortened versions of this format, with one or more fields excluded for redundancy reasons. 

## Class
A 1-byte (8-bit) field indicating the class of messages that the address can receive. 
In theory, this field is the same as the [“message class”](https://github.com/sybip/pyGT/wiki/Messages#message-class) field in the message headers, with the possible values:
* 0 - peer-to-peer
* 1 - multiparty
* 2 - shout
* 3 - emergency

In practice, the shout and emergency messages don’t use a destination address, so the only meaningful values in an addressing context are 0 and 1. 

## App ID
[Application ID](https://github.com/sybip/pyGT/wiki/Application-ID), a 16-bit numeric field enabling a user-agent application to only receive the messages addressed to it and discard the rest. The AppID of the [official goTenna app](https://github.com/sybip/pyGT/wiki/goTenna-App) is 0x3fff. 

## GID (goTenna ID)
This 6-byte (48-bit) field is the actual user/endpoint identity on the network, used in contact management, message addressing and routing. 
It has sufficient capacity to accommodate most numbering schemes such as international phone numbers, globally random identifiers, MAC or IPv4 addresses etc, but insufficient for key-based identifiers like Serval SIDs, Bitmessage addresses, Tox IDs, Tor onions or any type of cryptographic hash. 

## Tag
An extra 8-bit address field with no role in the mesh routing layer, which is forwarded transparently by the network. Set to zero by default. 
In the goTenna app, the tag is used by the group chat feature to identify the participant number. 

## Hash
A 16-bit hash calculated from the first 9 bytes of the address (Class + AppID + GID) using the (undocumented) [GTH16 algorithm](https://github.com/sybip/pyGT/wiki/GTH16-hash-algorithm). 
A mostly internal-use field, not used anywhere on the user-side of the GTM system. 
