For a practical implementation of the concepts discussed below, see the [gtm-lab playground](https://github.com/sybip/gtm-lab), an open-source project to study and implement the goTenna Mesh radio protocols on generic hardware.

# Overview
The radio protocol is a connectionless (handshake-less) protocol, based on broadcast datagrams.

# Operating frequencies
(source: version 1.1.8 [serial console](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console) commands `set_region` and `dumpfreqs`)

| region | min freq | max freq | power| chans | channel step | control chans | data chans |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 (US, CA) | 902500000 | 927500000 | 1W | 51 | 500000 | 1 25 49 | 7 42 41 46 48 45 11 18 6 2 26 13 19 39 37 43 10 15 20 50 16 21 32 22 23 0 40 9 35 33 28 34 24 31 17 30 27 44 14 4 3 29 38 36 5 12 8 47 |
| 2 (EU) | 869425000 | 869625000 | 0.5W | 5 | 50000 | 0 4 | 1 2 3 |
| 4, 5 (AU, NZ) | 915500000 | 927500000 | 1W | 25 | 500000 | 1 12 23 | 7 11 18 6 2 13 19 10 15 20 16 21 22 0 9 24 17 14 4 3 5 8 |
| 6 (??) | 920500000 | 924500000 | 0.5W | 9 | 500000 | 0 8 | 7 6 2 1 4 3 5 |

Regions 0, 3, 7, 8, 9 were rejected as `invalid region, defaulted to 1`.

# Waveform description

| | |
|--|--|
| transmission type | FHSS |
| modulation type | FSK (2GFSK) |
| data shaping | BT=0.5 |
| frequency deviation | 12500 Hz |
| bitrate | 24000 bps |
| dc-free method | None |
| preamble polarity | 0x55 |
| sync size | 2 bytes |
| sync word | 0x2D 0xD4 |
| error correction | Reed-Solomon |
| RS parameters | nsym=8, fcr=1 |
| max packet size<sup>1</sup> | 116 bytes |

<sup>1</sup> including error correction, preamble and sync word

<sup>2</sup> was incorrectly specified as 0xAA in earlier versions of this document

# Packet types

There are two categories of packets: control packets and data packets:
- **control packets** have very small payloads, long preambles, and can be transmitted on any control channel, at any time without prior notification; the control packets known so far are TIME (type 0), SYNC (type 1) and ACK (type 3)
- **data packets** have small preambles, large payloads and are transmitted on the specific data channel indicated in a previous SYNC packet; the only known data packet type is DATA (type 2)

| name | type | definition | pre+sync | size(encap) | size(strip) | format | on chan | notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SYNC | 1 | beginning of a data transmission | 95 | 16 | 4 | fixed | CTRL | |
| ACK | 3 | [delivery acknowledgement](https://github.com/sybip/pyGT/wiki/Message-Acknowledgement-(ACK)) | 95 | 16 | 4 | fixed | CTRL | |
| TIME | 0 | time synchronization packet | 95 | 16 | 4 | fixed | CTRL | |
| DATA | 2 | a fragment of a data transmission | 12 | <=104 | <=90 | data | DATA | |

In brief, the receiving strategy is to scan the control channels in a loop, listening for preambles; when a preamble has been detected, stay on the channel, receive the control packet and then proceed as indicated by the packet type:
- if ACK, process packet and resume control channel scanning immediately;
- if SYNC, receive a **data transmission** comprising one or more DATA fragments (explained below)

# Packet encapsulation

Packets transmitted over radio are encapsulated in an envelope consisting of a 2-byte header specifying the packet size and type, an obfuscated CRC16 code and an 8-byte Reed-Solomon error correction code - in total, a 12-byte overhead. 
```
stxxxx...xxccrrrrrrrr

 t = type
 x = payload
 s = size(t + x + c + r) = size(x) + 11
 c = crc16(s + t + x) xor 0xabcd
 r = reedsolo(s + t + x + c)
```

# Packet formats
## SYNC packet
Control packet sent at the beginning of a data transmission. 

| byte | description |
|---|---|
| 0 | initial data channel |
| 1 | number of DATA packets |
| 2 | initial TTL |
| 3 | current TTL |

## ACK packet
Control packet acknowledging the delivery of a point-to-point data transmission.

| byte | description |
|---|---|
| 0-1 | message Hash ID (16-bit) |
| 2 (bits 5-8) | number of hops |
| 2 (bits 0-4) | initial TTL |
| 3 | current TTL |

## TIME packet
Control packet used for synchronizing the time across all devices in range (GTM devices do not have a battery-powered clock). Related: [serial console](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console) command `trx_time`.

| byte | description |
|---|---|
| 0-3 | UNIX timestamp (32-bit) |

## DATA packet
A fragment of a DATA object sent as part of a data transmission.

| byte | description |
|---|---|
| 0 | fragment length |
| 1 | fragment index (0=first) |
| 2-end | fragment data bytes |

# Data transmission

## Implementation
A data transmission comprises a SYNC control packet, followed by the data object transmitted as a series of DATA packets. 
- the SYNC packet indicates the number of fragments (DATA packets) in the data transmission, the initial data channel, as well as the initial and current TTLs of the object (see [Mesh protocol](https://github.com/sybip/pyGT/wiki/Mesh-protocol))
- the DATA packets contain fragments of the data object, up to maximum fragment size (90 bytes by default) each.

Within the radio protocol, data channels are always referenced by their *index in the regional data channel map* (for example, in the US band, data channel 3 is radio channel 46), and incremented by 1 *before* each DATA packet transmission, thus achieving a frequency hopping effect. 

### Example (using US channel map)
| | Chan Index | Chan Number |
|---|---|---|
| if initial data channel from SYNC packet is: | 5 | |
| first DATA packet will be sent on data channel | 6 | 11 |
| second DATA packet on data channel | 7 | 18 |
| third DATA packet on data channel | 8 | 6 |
| ... and so on |||

## Data object format
The data object is a precursor of the API [Message object](https://github.com/sybip/pyGT/wiki/Messages), as such they share certain similarities. 

However, a major difference is that the data object does not use TLV encoding at the top level; the elements (DEST, 0x04, DATA) are simply concatenated, starting with the known-length structures and ending with the content blob.

Another significant difference is that radio data objects do not contain a HOPS or TTL element; instead, this information is part of the SYNC packet.

Example:
```
API Message: 060a003fff555555555555000403ff0000051efb100100005444444444445c1111110012012e32425b5f29fec88feabcee200201e4
Radio DATA:      003fff55555555555500    ff0000    fb100100005444444444445c1111110012012e32425b5f29fec88feabcee
```

See also:
- [Metalogger Sample Code](https://gist.github.com/sybip/4b754010cf5a667c161f3ae3d8d106ef) - goTenna traffic logging using a [gtm-lab receiver](https://github.com/sybip/gtm-lab) and 60 lines of code